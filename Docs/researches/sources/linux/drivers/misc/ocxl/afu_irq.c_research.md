# Research: sources/linux/drivers/misc/ocxl/afu_irq.c

## Purpose
`afu_irq.c` manages per-context AFU interrupts for OCXL accelerators. It allocates hardware interrupts from the OCXL link, maps them to Linux virtual IRQs, optionally attaches caller-provided handlers, exposes trigger-page addresses, and frees IRQ resources.

## Important APIs/data structures
The private `struct afu_irq` stores logical ID, hardware IRQ, virq, IRQ name, optional handler/free callback, and private data. Public APIs include `ocxl_afu_irq_alloc()`, `ocxl_afu_irq_free()`, `ocxl_afu_irq_free_all()`, `ocxl_irq_set_handler()`, `ocxl_afu_irq_get_addr()`, and offset/ID conversion helpers. Allocation uses the context `irq_idr` and `irq_lock`.

## Control flow
Allocation creates an `afu_irq`, reserves an ID within `MAX_IRQ_PER_CONTEXT`, allocates a hardware IRQ from the link, maps it with `irq_create_mapping()`, requests the Linux IRQ with `afu_irq_handler()`, and returns the ID. The generic handler traces the event and calls a registered private handler if present. Free removes the IDR entry, unmaps any userspace mapping for the trigger page, releases Linux IRQ mapping, calls the private cleanup callback, frees the link IRQ, and releases memory.

## Dependencies
The file depends on Linux IRQ and IRQ domain APIs, PowerNV OCXL architecture helpers, XIVE IRQ data for trigger page lookup, OCXL internal structures, and tracepoints.

## Integration points
`file.c` uses these APIs for `OCXL_IOCTL_IRQ_ALLOC`, `OCXL_IOCTL_IRQ_FREE`, and eventfd-backed `OCXL_IOCTL_IRQ_SET_FD`. `context.c` maps IRQ trigger pages into userspace via `ocxl_afu_irq_get_addr()`. Link IRQ allocation/free is delegated to `ocxl_link_irq_alloc()` and `ocxl_link_free_irq()`.

## Risks
`ocxl_afu_irq_free_all()` iterates the IDR and frees IRQ objects without removing entries in this file; changes to IDR destruction assumptions must be careful. Trigger address retrieval depends on `irq_get_chip_data()` returning `struct xive_irq_data`. Freeing an IRQ with an active mmap must invalidate mappings through `unmap_mapping_range()`.

## Test/build signals
Build requires OCXL link and XIVE support. Runtime signals include successful IRQ allocation, virq mapping, userspace trigger-page mmap, eventfd signal delivery, tracepoints for IRQ receive/free, and clean cleanup on context close.
