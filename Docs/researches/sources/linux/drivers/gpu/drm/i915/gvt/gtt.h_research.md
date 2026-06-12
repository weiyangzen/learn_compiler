# Research: sources/linux/drivers/gpu/drm/i915/gvt/gtt.h

## Purpose
`gtt.h` declares the data model and APIs for Intel GVT GGTT and PPGTT virtualization. It defines entry types, address translation operations, per-device GTT state, per-vGPU memory objects, shadow page tables, and public lifecycle/translation functions.

## Important APIs and Data Structures
`struct intel_gvt_gtt_entry` stores a 64-bit GTT value plus its semantic type. `struct intel_gvt_gtt_pte_ops` abstracts entry access and bit manipulation, while `struct intel_gvt_gtt_gma_ops` abstracts address-to-index calculations. `enum intel_gvt_gtt_type` identifies GGTT entries, PPGTT root entries, page-table entries, large-page entries, and page-table pages. `struct intel_vgpu_mm` represents either a GGTT mm or PPGTT mm with kref and pin count. `struct intel_vgpu_ppgtt_spt` represents one shadow page table paired with a guest page-table GFN.

The declared APIs cover GTT init/cleanup, GGTT reset and MMIO emulation, PPGTT mm find/get/put, pin/unpin, out-of-sync/post-shadow flushing, and GMA-to-GPA translation.

## Control Flow
The header supports a lifecycle where global GVT GTT state is initialized first, each vGPU creates a GGTT mm and scratch page tables, PPGTT mm objects are created or found as guest contexts appear, workloads pin mm objects while active, guest page writes update shadow page tables, and cleanup releases PPGTTs, GGTTs, scratch pages, and global resources.

## Dependencies
The header depends on Linux kernel list, kref, mutex, radix tree, and page types, plus i915 `gt/intel_gtt.h`. It forward declares `struct intel_gvt`, `struct intel_vgpu`, and `struct intel_vgpu_mm` for cross-subsystem use.

## Integration Points
`gvt.h` embeds `struct intel_gvt_gtt` in the global GVT object and `struct intel_vgpu_gtt` in each vGPU. Display decode, execlist emulation, scheduler/workload code, MMIO handlers, and page-track code all rely on the APIs declared here.

## Risks
Many structures encode ownership and lifetime assumptions: krefs track mm objects, atomic refcounts track shadow page tables, radix trees map shadow MFNs, and page tracking maps guest GFNs. Misusing these APIs can leak DMA mappings, leave stale shadow entries, or translate using an unshadowed mm. Type correctness in `enum intel_gvt_gtt_type` is central to safe page-table walking.

## Test and Build Signals
Build signals include users compiling against the declared APIs and structure fields. Runtime validation should cover creation/destruction of GGTT and PPGTT mm objects, page-table write tracking, pin/unpin balance, post-shadow flushing, out-of-sync synchronization, and GMA-to-GPA translation for both GGTT and PPGTT address spaces.
