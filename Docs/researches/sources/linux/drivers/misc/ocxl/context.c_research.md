# Research: sources/linux/drivers/misc/ocxl/context.c

## Purpose
`context.c` manages OCXL per-process AFU contexts. It allocates PASIDs, attaches process elements to the OCXL link, maps per-process MMIO and AFU IRQ trigger pages into userspace, reports XSL fault errors, detaches contexts, and frees resources.

## Important APIs/data structures
Public APIs include `ocxl_context_alloc()`, `ocxl_context_attach()`, `ocxl_context_mmap()`, `ocxl_context_detach()`, `ocxl_context_detach_all()`, and `ocxl_context_free()`. It uses `struct ocxl_context`, `struct ocxl_afu`, context status values such as `OPENED`, `ATTACHED`, and `CLOSED`, context `irq_idr`, wait queue `events_wq`, and XSL error fields.

## Control flow
Allocation reserves a PASID from the AFU context IDR, initializes locks/queues/IRQs, and takes an AFU reference. Attach validates status, derives PIDR from the process mm, and calls `ocxl_link_add_pe()` with the XSL fault callback. mmap validation distinguishes per-process MMIO offsets from IRQ trigger offsets; page faults insert PFNs for the correct per-PASID MMIO window or XIVE trigger page. Detach marks the context closed, terminates the PASID through AFU control config, removes the PE from the link, and preserves the context on `-EBUSY` to avoid freeing a PASID still usable by hardware.

## Dependencies
The file depends on scheduler/mm context data, VM fault insertion, OCXL link and IRQ helpers, config helpers, and tracepoints.

## Integration points
`file.c` creates contexts on AFU device open, attaches them via ioctl, maps them via mmap, and frees them on release. `afu_irq.c` supplies trigger-page addresses and IRQ cleanup. `core.c` force-detaches all contexts during AFU removal.

## Risks
PASID lifetime is safety-critical. If AFU termination times out, the context cannot be freed without risking hardware referencing a stale PE. mmap faults require attached status for MMIO but not for IRQ trigger pages. Force-detach invalidates mappings to prevent userspace access after device unbind/rebind.

## Test/build signals
Build requires OCXL internals and architecture link helpers. Runtime signals include PASID allocation, successful attach to current mm, valid per-process MMIO mapping, IRQ trigger mapping, XSL fault wakeups, clean detach, and correct `-EBUSY` behavior on PASID termination timeout.
