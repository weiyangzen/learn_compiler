# Research: sources/linux/arch/x86/include/asm/posix_types.h

## Purpose
Selects the correct x86 POSIX type ABI surface by including the 32-bit or 64-bit variant.

## Important APIs/Data Structures
- The entire file is the `CONFIG_X86_32` switch between `asm/posix_types_32.h` and `asm/posix_types_64.h`.

## Control Flow
Pure compile-time selection based on the target ABI.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_X86_32`.

## Integration Points
- Pulled in wherever userspace-visible or ABI-sensitive POSIX type definitions are needed on x86.

## Risks
- The include choice is ABI-critical; using the wrong variant would break userspace structure layouts and syscall interfaces.

## Test/Build Signals
- Cross-building both x86_32 and x86_64 is the primary validation signal.
