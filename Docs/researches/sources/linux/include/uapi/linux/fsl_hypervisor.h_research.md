# Research: sources/linux/include/uapi/linux/fsl_hypervisor.h

## Purpose
This header defines the Freescale hypervisor management ioctl ABI for partition lifecycle control, inter-partition memory copy, doorbells, and guest device-tree property access.

## Important APIs/Data Structures
Key structs are `fsl_hv_ioctl_restart`, `fsl_hv_ioctl_status`, `fsl_hv_ioctl_start`, `fsl_hv_ioctl_stop`, `fsl_hv_ioctl_memcpy`, `fsl_hv_ioctl_doorbell`, and `fsl_hv_ioctl_prop`. Ioctls under type `0xAF` include partition restart, get status, start, stop, memcpy, doorbell, get property, and set property.

## Control Flow
Userspace fills a command struct and issues an `_IOWR` ioctl. The driver calls the hypervisor, writes the hypervisor return code into `ret`, and may copy output fields such as status or property data.

## Dependencies
It includes `linux/types.h` and relies on ioctl macros through kernel UAPI availability.

## Integration Points
It integrates with Freescale/NXP embedded hypervisor management drivers, partition control tooling, inter-partition communication, and device-tree management.

## Risks
The ABI passes userspace virtual addresses as `__u64` fields, so pointer validation and compat behavior are important. Partition IDs can use `-1` semantics encoded in unsigned fields, which callers must handle deliberately.

## Test/Build Signals
Signals include hypervisor driver builds, ioctl structure-size checks, partition lifecycle tests on supported platforms, and property/memcpy error-path tests.
