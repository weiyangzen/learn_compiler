# Research: sources/linux/include/soc/qcom/ocmem.h

## Purpose
This header exposes the Qualcomm On Chip Memory allocator interface. OCMEM allows clients such as graphics, camera/video, and audio hardware to allocate low-latency on-chip memory according to performance and power needs.

## Important APIs/Data Structures
`enum ocmem_client` currently defines `OCMEM_GRAPHICS` and `OCMEM_CLIENT_MAX`. `struct ocmem` is opaque. `struct ocmem_buf` describes an allocation with `offset`, physical/device `addr`, and `len`. Enabled APIs are `of_get_ocmem()`, `ocmem_allocate()`, and `ocmem_free()`. Disabled-config stubs return `ERR_PTR(-ENODEV)` for getters/allocations and make free a no-op.

## Control Flow
A device obtains an OCMEM handle with `of_get_ocmem()`, allocates a buffer for a client and size, uses the returned address/length in hardware programming, then releases it with `ocmem_free()`. If `CONFIG_QCOM_OCMEM` is disabled, callers see standard error pointers.

## Dependencies
It includes `<linux/device.h>` and `<linux/err.h>`. The conditional API depends on `IS_ENABLED(CONFIG_QCOM_OCMEM)`.

## Integration Points
It integrates with device-tree-discovered OCMEM providers and clients that need shared on-chip memory. The enum suggests current allocation policy is limited, with comments noting future multi-client expansion.

## Risks
Clients must check error pointers before using buffers. The API exposes raw address/length fields, so misuse can program devices with invalid memory. Multi-client behavior is limited by the allocator implementation and not solved in this header.

## Test/Build Signals
Build signals include both enabled and disabled OCMEM configurations. Runtime signals include successful provider lookup, allocations of expected size, correct hardware use of returned addresses, and proper free/no-leak behavior.
