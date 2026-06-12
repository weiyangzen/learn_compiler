# Research: sources/linux/drivers/gpu/drm/xe/xe_lmtt.c

## Purpose
`xe_lmtt.c` implements the Local Memory Translation Table manager used by SR-IOV PF drivers to map VF guest local-memory offsets to PF VRAM backing pages. It selects the LMTT format, allocates page-table BOs, programs hardware directory pointers, populates mappings, drops VF page tables, and invalidates GT and MERT TLBs.

## Important APIs/Data Structures
Public APIs include `xe_lmtt_init()`, `xe_lmtt_init_hw()`, `xe_lmtt_invalidate_hw()`, `xe_lmtt_prepare_pages()`, `xe_lmtt_populate_pages()`, `xe_lmtt_drop_pages()`, `xe_lmtt_estimate_pt_size()`, and `xe_lmtt_page_size()`. Main data structures are `struct xe_lmtt`, `struct xe_lmtt_pt`, and `struct xe_lmtt_ops`.

The ops table abstracts two-level and multi-level variants through root level, entry count, entry size, address shift/index, and PTE encoding functions.

## Control Flow
`xe_lmtt_init()` asserts PF mode, exits if the device lacks LMTT, picks multi-level ops for graphics version 12.60+ and two-level otherwise, allocates the root directory BO, and registers managed cleanup. `xe_lmtt_init_hw()` writes the root directory pointer into each GT on the tile and into MERT on the root tile when present.

For a VF, `xe_lmtt_prepare_pages()` allocates a subtree for the requested range. `xe_lmtt_populate_pages()` walks the BO resource cursor and writes encoded leaf PTEs for each LMTT page. `xe_lmtt_drop_pages()` invalidates the root PDE, sends TLB invalidation, and recursively frees child page tables. `xe_lmtt_invalidate_hw()` invalidates all GT TLBs and then MERT LMTT if applicable.

## Dependencies
The implementation depends on DRM managed actions, Xe BO pin/map helpers, MMIO, TLB invalidation, MERT invalidation, SR-IOV state, tile iteration, VRAM resource cursors, and map helpers. It uses `regs/xe_gt_regs.h` and `regs/xe_mert_regs.h`.

## Integration Points
SR-IOV PF provisioning code uses the prepare/populate/drop APIs when assigning local memory to VFs. Hardware reset paths call `xe_lmtt_init_hw()` to restore directory pointers. MERT integration is needed on root tiles for platforms with standalone MERT.

## Risks
The code assumes PF-only usage and heavily relies on assertions for invalid caller state. Error unwind in recursive allocation can leave partial child tables unless callers drop the VF entry. Page size, alignment, and address field fitting depend on the selected ops table. `lmtt_leaf_pt()` mutates the local address while walking and must stay consistent with ops-level index semantics.

## Test/Build Signals
The header exposes real functions only under `CONFIG_PCI_IOV`; this C file also includes `tests/xe_lmtt_test.c` when Xe KUnit tests are built in. Runtime signals include successful VRAM BO allocation, valid 64 KiB-aligned directory pointers, successful GuC TLB invalidation fences, and no LMTT/MERT invalidation errors in SR-IOV logs.
