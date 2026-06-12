# Research: sources/linux/drivers/gpu/drm/i915/gt/gen6_ppgtt.c

## Purpose
This file implements Gen6/Gen7 per-process GTT support, including PPGTT enablement, page-directory/table allocation, PTE insertion/clearing, GGTT-resident page-directory binding, pin/unpin, scratch setup, and cleanup.

## Important APIs/Data Structures
Key exported functions are `gen7_ppgtt_enable()`, `gen6_ppgtt_enable()`, `gen6_ppgtt_pin()`, `gen6_ppgtt_unpin()`, and `gen6_ppgtt_create()`. Important internal helpers include `gen6_write_pde()`, `gen6_ppgtt_clear_range()`, `gen6_ppgtt_insert_entries()`, `gen6_flush_pd()`, `gen6_alloc_va_range()`, `gen6_ppgtt_init_scratch()`, `pd_vma_bind()`, `pd_vma_unbind()`, and `gen6_alloc_top_pd()`. It uses `struct gen6_ppgtt` from the header.

## Control Flow
Creation allocates `gen6_ppgtt`, initializes the base PPGTT VM, installs VM callbacks, sets DMA allocation and PTE encoding hooks, creates scratch page/table state, and allocates a top page directory represented by a GGTT VMA. VA allocation walks PDEs under the page-directory lock, consumes stashed page tables, fills them with scratch PTEs, increments usage counts, and flushes PDEs if the page directory is globally bound. Insert and clear update PTE arrays and page-size metadata. Pinning locks VM objects and pins the page-directory VMA high in GGTT; unpin drops the pin count and VMA pin.

## Dependencies
The file depends on GEM internal object creation, page-table allocation helpers, scatterlist DMA iteration, GT/uncore register access, GGTT invalidation, vGPU/PPGTT feature predicates, runtime PM, and i915 VM reservation locking.

## Integration Points
It integrates the i915 VM abstraction with Gen6 hardware PPGTT layout. VM callbacks installed here are called by VMA bind/unbind and object mapping paths. The dummy page-directory object and custom VMA ops connect the PPGTT page directory to GGTT pinning.

## Risks
Hardware cannot remove PDEs on the fly, so clear operations reset PTEs to scratch and defer unused page-table freeing to unbind. PDE writes require ordering, readback, and GGTT invalidation. Pin-count handling works around limited VMA pin counts. Concurrency around page-directory entries depends on the PD spinlock and flush mutex.

## Test/Build Signals
Build signals include all VM, GGTT, page-table, and register macros resolving. Runtime pass signals are successful PPGTT creation/pin/unpin, correct scratch fallback mappings, stable VMA binds using inserted PTEs, no page-table use-count underflow, and correct register enablement for Gen6/Gen7.
