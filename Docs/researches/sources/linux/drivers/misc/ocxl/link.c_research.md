# Research: sources/linux/drivers/misc/ocxl/link.c

## Purpose
Implements the OpenCAPI link layer that is shared by PCI functions in the same device slot. It allocates the Shared Process Area (SPA), manages process elements (PEs), wires XSL translation-fault interrupts, handles secondary TLB invalidation, and exports link/IRQ helpers for OCXL users.

## Important APIs/Data Structures
Key exported APIs are `ocxl_link_setup()`, `ocxl_link_release()`, `ocxl_link_add_pe()`, `ocxl_link_update_pe()`, `ocxl_link_remove_pe()`, `ocxl_link_irq_alloc()`, and `ocxl_link_free_irq()`. Internal structures include `struct ocxl_link`, `struct spa`, `struct pe_data`, and `struct xsl_fault`. The SPA is an array of `struct ocxl_process_element`; `spa->pe_tree` maps PE handles/PASIDs to `pe_data`.

## Control Flow
`ocxl_link_setup()` reuses an existing slot-level link or allocates one with SPA memory, XSL IRQ setup, platform SPA setup, and optional LPAR mapping. XSL IRQs read fault registers, look up the PE under RCU, pin the `mm`, and schedule bottom-half work. The bottom half calls `copro_handle_mm_fault()`, performs hash-page support when radix is disabled, and acknowledges restart or address error. PE add/update/remove paths serialize on `spa_lock`, update SPA memory, synchronize with barriers, and ask platform code to clear cached PE state.

## Dependencies
Depends on powerpc OpenCAPI platform hooks in `asm/pnv-ocxl.h`, XIVE IRQ allocation, copro/MMU helpers, `mmu_notifier`, radix trees, RCU, workqueues, PCI, and OCXL tracepoints.

## Integration Points
Called by higher OCXL function/context code outside this file to bind PASIDs to user or kernel address spaces. Platform callbacks own SPA registration and NPU cache invalidation. Tracepoints in `trace.h` expose PE lifecycle, MMU notifier ranges, and fault acknowledgements.

## Risks
Correct teardown relies on AFUs quiescing PASIDs before PE removal; late faults are tolerated but become address errors. `mm_count` and `mm_users` references must stay balanced between PE lifetime and fault bottom halves. Platform hooks and barrier placement are essential because stale NPU PE cache entries can access wrong address spaces.

## Test/Build Signals
Build coverage requires OCXL on powerpc with XIVE/OpenCAPI support. Useful runtime signals are `ocxl_fault`, `ocxl_fault_ack`, `ocxl_context_add/remove`, and notifier tracepoints during AFU attach/detach, page faults, and process teardown.
