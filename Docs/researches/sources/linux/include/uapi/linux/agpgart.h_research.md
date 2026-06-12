# Research: sources/linux/include/uapi/linux/agpgart.h

## Purpose
`agpgart.h` defines the legacy userspace ABI for `/dev/agpgart`, used to manage AGP aperture information, memory allocation, binding, unbinding, and chipset operations.

## Important APIs/Data Structures
Ioctls include `AGPIOC_INFO`, `AGPIOC_ACQUIRE`, `AGPIOC_RELEASE`, `AGPIOC_SETUP`, `AGPIOC_RESERVE`, `AGPIOC_PROTECT`, `AGPIOC_ALLOCATE`, `AGPIOC_DEALLOCATE`, `AGPIOC_BIND`, `AGPIOC_UNBIND`, and `AGPIOC_CHIPSET_FLUSH`. Structures include `agp_version`, `agp_info`, `agp_setup`, `agp_segment`, `agp_region`, `agp_allocate`, `agp_bind`, and `agp_unbind`.

## Control Flow
Userspace opens `/dev/agpgart`, queries aperture info, acquires the bridge, configures mode, allocates AGP memory, binds it at a page offset in the aperture, uses it for graphics operations, then unbinds, deallocates, and releases the bridge.

## Dependencies
The header includes `linux/types.h` and relies on ioctl encoding macros available through userspace/kernel include context.

## Integration Points
It integrates legacy DRM/XFree86-style graphics stacks and chipset-specific AGP kernel support.

## Risks
This is a low-level memory-management ABI. Incorrect binding offsets or protection flags can destabilize graphics memory. Pointer-looking ioctl type declarations are historical and must remain ABI-compatible.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number stability, legacy graphics userspace build checks, and hardware or emulated AGP tests for acquire/setup/allocate/bind/unbind flows.
