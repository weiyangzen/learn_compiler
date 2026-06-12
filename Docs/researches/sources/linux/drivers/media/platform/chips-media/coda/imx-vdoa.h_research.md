# Research: sources/linux/drivers/media/platform/chips-media/coda/imx-vdoa.h

## Purpose
`imx-vdoa.h` declares the optional public interface for the i.MX VDOA helper used by media drivers. It lets callers compile whether VDOA support is enabled or not.

## Important APIs/data structures
The header forward-declares `struct vdoa_data` and `struct vdoa_ctx`. When `CONFIG_VIDEO_IMX_VDOA` or `CONFIG_VIDEO_IMX_VDOA_MODULE` is enabled, it declares context creation, configuration, destruction, run, and wait functions. When disabled, it provides no-op inline fallbacks: context creation returns `NULL`, configuration and wait return success, and run/destroy do nothing.

## Control flow
Callers can write one control path around this API: create a context, configure dimensions/format, run a transfer with source and destination DMA addresses, wait for completion, and destroy the context. In non-VDOA builds the same calls compile away, so callers must treat a `NULL` context as unavailable acceleration.

## Dependencies
The header expects Linux scalar types such as `u32` and `dma_addr_t` to be visible from prior includes in the consuming translation unit. It does not include those headers itself. Its behavior depends on Kconfig symbols for conditional declarations.

## Integration points
This is the compile-time bridge between CODA/media code and the optional `imx-vdoa` platform module. The exported symbols are implemented in `imx-vdoa.c`; the stub implementation avoids hard dependencies when the helper is not selected.

## Risks
The disabled stubs return success for configuration and wait, which is convenient for optional integration but can mask missing acceleration unless callers explicitly handle `NULL` contexts. The header relies on external type includes, so include ordering matters. API users must avoid dereferencing a fallback `NULL` `struct vdoa_ctx`.

## Test/build signals
Useful build signals are successful compilation with VDOA built-in, as a module, and disabled. Runtime signals depend on whether callers correctly branch around a `NULL` context and whether enabled builds resolve the exported symbols from `imx-vdoa.c`.
