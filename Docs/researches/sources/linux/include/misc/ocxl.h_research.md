# Research: sources/linux/include/misc/ocxl.h

## Purpose
This header defines the in-kernel OpenCAPI (OCXL) service API. It lets other drivers open OpenCAPI PCI functions, enumerate and reference AFUs, allocate and attach contexts, manage AFU interrupts, access global MMIO, configure AFU/function metadata, and manage OpenCAPI link process elements.

## Important APIs and Data Structures
`struct ocxl_afu_config` describes AFU identity, MMIO windows, LPC/special memory, PASID, and actag capabilities. `struct ocxl_fn_config` describes DVSEC locations and function-wide limits. `enum ocxl_endian` controls MMIO byte order. `struct ocxl_fn`, `struct ocxl_afu`, and `struct ocxl_context` are opaque handles. APIs cover function open/close/list/fetch, AFU refcounting/private data/config access, context alloc/free/attach/detach, IRQ alloc/free/address/handler registration, MMIO read/write/set/clear, config-space helpers, TL setup, PASID termination, link setup/release, process element add/remove, and link IRQ allocation.

## Control Flow
A client opens a PCI function, inspects or fetches AFUs, allocates a context for an AFU, attaches an mm with AMR restrictions, allocates IRQs and handlers if needed, then accesses AFU global MMIO or configures link process elements. Cleanup reverses those steps: detach context, free IRQs/context, put AFUs, and close the function/link.

## Dependencies
The header depends on Linux PCI definitions and references memory-management, address-space, interrupt, module, and list types through included kernel headers. It assumes OCXL core implementation and OpenCAPI-capable hardware/firmware.

## Integration Points
It is an in-kernel library surface for OCXL client drivers such as accelerator or storage drivers. Configuration helpers integrate with PCI DVSEC parsing, while link helpers integrate AFU PASIDs with process address spaces and translation-fault callbacks.

## Risks
The API is lifecycle-heavy: AFU references, context attachment, IRQ handlers, and link handles must be released in the right order. PASID termination requires caller-side serialization. MMIO endian selection must match AFU registers. Compatibility helpers retained for other drivers broaden the API surface and increase misuse risk.

## Test and Build Signals
Build coverage requires OCXL and PCI support. Runtime signals include successful function open, AFU enumeration, context attach/detach, IRQ trigger-page allocation and callback delivery, correct MMIO endian reads/writes, PASID/actag configuration, link PE add/remove, and clean teardown with no leaked references.
