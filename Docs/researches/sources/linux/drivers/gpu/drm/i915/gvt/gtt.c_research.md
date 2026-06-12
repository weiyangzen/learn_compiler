# Research: sources/linux/drivers/gpu/drm/i915/gvt/gtt.c

## Purpose
`gtt.c` implements GVT graphics translation table virtualization. It maintains per-vGPU GGTT state, shadows guest PPGTT page tables into host DMA mappings, translates graphics memory addresses to guest physical addresses, emulates guest GGTT MMIO accesses, manages scratch page tables, and cleans or restores host GGTT state.

## Important APIs and Data Structures
Public APIs include `intel_gvt_ggtt_validate_range()`, `intel_vgpu_create_ppgtt_mm()`, `intel_vgpu_get_ppgtt_mm()`, `intel_vgpu_put_ppgtt_mm()`, `intel_vgpu_pin_mm()`, `intel_vgpu_unpin_mm()`, `intel_vgpu_gma_to_gpa()`, `intel_vgpu_emulate_ggtt_mmio_read()`, `intel_vgpu_emulate_ggtt_mmio_write()`, `intel_vgpu_init_gtt()`, `intel_vgpu_clean_gtt()`, `intel_gvt_init_gtt()`, `intel_gvt_clean_gtt()`, `intel_vgpu_invalidate_ppgtt()`, `intel_vgpu_reset_ggtt()`, and `intel_gvt_restore_ggtt()`.

Key structures come from `gtt.h`: `struct intel_gvt_gtt_entry`, `struct intel_vgpu_mm`, `struct intel_vgpu_ppgtt_spt`, and `struct intel_vgpu_gtt`. Internally, `gen8_gtt_pte_ops` abstracts entry read/write, present/PSE/IPS bits, 64K split markers, and PFN extraction. `gen8_gtt_gma_ops` abstracts GMA index extraction for GGTT and PPGTT levels.

## Control Flow
Device init sets Gen8-style GTT ops, allocates a global scratch page, initializes the PPGTT LRU lock/list, and optionally preallocates out-of-sync shadow pages. Per-vGPU init creates a virtual GGTT mm, resets host GGTT ranges to the scratch page, initializes lists/radix trees, and builds a per-vGPU scratch page-table tree.

PPGTT shadowing starts when a root PDP array is wrapped in an `INTEL_GVT_MM_PPGTT` object. `shadow_ppgtt_mm()` walks present root entries, allocates shadow page tables for guest page-table GFNs, registers page tracking, populates child entries, maps guest leaf pages to DMA addresses, and writes shadow entries pointing at either mapped pages or child shadow tables. Guest writes to tracked page tables enter `ppgtt_write_protection_handler()`, which handles full-entry updates immediately and partial-entry updates through a post-shadow bitmap flushed by `intel_vgpu_flush_post_shadow()`. Optional out-of-sync mode temporarily disables page tracking for hot PTE pages and resynchronizes before workload submission.

GGTT MMIO writes update the virtual GGTT entry, handle split 32-bit writes to 64-bit entries through `partial_pte_list`, map present guest GFNs to DMA addresses, replace failed or non-present mappings with the scratch page, unmap the old host entry, write the host GGTT entry, and flush the GGTT. Reads return the virtual GGTT value for valid vGPU GM ranges.

## Dependencies
The file depends on i915 GGTT and uncore register APIs, DMA mapping, VFIO GPA read/write helpers, page tracking, radix trees, lists, krefs, and GVT resource macros from `gvt.h`. It calls `intel_gvt_dma_map_guest_page()`, `intel_gvt_dma_unmap_guest_page()`, `intel_vgpu_register_page_track()`, `intel_vgpu_enable_page_track()`, and `intel_vgpu_disable_page_track()`.

## Integration Points
Submission and command parsing code uses PPGTT mm objects and calls pin/unpin around workload execution. Framebuffer decode and execlist status mirroring call `intel_vgpu_gma_to_gpa()`. MMIO emulation routes guest GTT BAR accesses into the GGTT read/write functions. Suspend/resume calls `intel_gvt_restore_ggtt()` to rewrite saved host GGTT entries for active vGPUs.

## Risks
This file has high correctness risk because guest page-table writes, DMA mappings, shadow page-table lifetime, and host GGTT state must stay synchronized. Large page handling is partial: 64K entries are split into 4K shadow entries, 2M entries are mapped directly only if supported otherwise split, and 1G entries are rejected. Partial GGTT updates can leave temporary scratch mappings. Error paths must unmap DMA pages and invalidate child shadow tables to avoid leaks or stale translations.

## Test and Build Signals
Build signals require Gen8 GTT macros, DMA APIs, page tracking, and VFIO helpers. Runtime signals include successful vGPU boot, guest workloads with both 3-level and 4-level PPGTT roots, GGTT writes followed by correct host mapping, no stale DMA mappings during reset/cleanup, correct GMA-to-GPA translation for framebuffer and HWSP addresses, and stable behavior under partial PTE writes and PPGTT invalidation.
