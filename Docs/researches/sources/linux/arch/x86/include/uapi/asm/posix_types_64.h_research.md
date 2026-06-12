# Research: sources/linux/arch/x86/include/uapi/asm/posix_types_64.h

## Purpose
Defines 64-bit x86 UAPI POSIX legacy scalar types where the generic layer still needs architecture overrides.

## Important APIs/Data Structures
Key typedefs are `__kernel_old_uid_t`, `__kernel_old_gid_t`, and `__kernel_old_dev_t`.

## Control Flow
No executable flow. These typedefs anchor old or compatibility-facing fields for 64-bit x86 userspace ABI.

## Dependencies
Includes `asm-generic/posix_types.h`.

## Integration Points
Provides the concrete LP64 flavor selected by `posix_types.h` for native x86_64 builds.

## Risks
Even these small typedefs are ABI-sensitive because they can affect old stat or IPC structure compatibility.

## Test/Build Signals
Build signal is correct header resolution for x86_64 userspace builds.
