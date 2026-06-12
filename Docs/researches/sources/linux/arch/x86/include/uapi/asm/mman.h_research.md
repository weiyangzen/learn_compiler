# Research: sources/linux/arch/x86/include/uapi/asm/mman.h

## Purpose
Adds x86-specific memory-mapping flags on top of the generic `mman` UAPI.

## Important APIs/Data Structures
The local interfaces are `MAP_32BIT` and `MAP_ABOVE4G` after inclusion of `<asm-generic/mman.h>`.

## Control Flow
Userspace passes these flags to `mmap()`, and the kernel’s arch-specific memory-placement logic interprets them when choosing virtual address ranges.

## Dependencies
Depends on generic `asm-generic/mman.h` definitions.

## Integration Points
Bridges generic `mmap` behavior with x86-specific virtual-address placement semantics, especially for low-address or above-4G allocation constraints.

## Risks
Wrong flag values or mismatched kernel interpretation can break applications that rely on specific placement for JITs, compatibility, or pointer-range constraints.

## Test/Build Signals
Build signal is UAPI compilation. Runtime signal is correct `mmap()` address-placement behavior for callers using these x86 extensions.
