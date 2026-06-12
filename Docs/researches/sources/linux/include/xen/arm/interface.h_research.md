# Research: sources/linux/include/xen/arm/interface.h

## Purpose
This header defines ARM-specific Xen public interface primitives: guest handle encoding, Xen integer types, VCPU limits, and ARM-compatible shared time structures.

## Important APIs/Data Structures
Macros include `uint64_aligned_t`, `__DEFINE_GUEST_HANDLE`, `DEFINE_GUEST_HANDLE_STRUCT`, `DEFINE_GUEST_HANDLE`, `GUEST_HANDLE`, and `set_xen_guest_handle`. It aliases `__HYPERVISOR_platform_op_raw` to `__HYPERVISOR_platform_op`, defines `xen_pfn_t`, `xen_ulong_t`, and `xen_long_t` as 64-bit types with printf formats, and sets `MAX_VIRT_CPUS` to 1. `struct arch_vcpu_info` and `struct arch_shared_info` are empty ARM-specific extension points. `struct pvclock_vcpu_time_info` and `struct pvclock_wall_clock` describe time data shared with guests.

## Control Flow
There is no runtime flow. Public Xen structs include these definitions so ARM code can pass guest pointers through explicit handle types and consume shared time fields in a consistent ABI format.

## Dependencies
It includes fixed-width integer definitions through the surrounding interface environment and is consumed by other Xen public headers. The aligned 64-bit type and handle layout are ABI dependencies.

## Integration Points
It integrates ARM Linux guests with Xen public interfaces for hypercalls, grant tables, event channels, shared info, and pvclock-compatible time structures.

## Risks
Guest handles and 64-bit alignment must remain ABI-stable. `MAX_VIRT_CPUS` being 1 reflects this interface snapshot and may not match newer Xen capabilities if copied blindly. Empty arch structs still carry ABI meaning and should not be repurposed without coordination.

## Test/Build Signals
Build signals include public Xen headers compiling for ARM with correct handle types. Runtime/ABI signals include successful hypercalls using guest handles and correct interpretation of shared time fields.
