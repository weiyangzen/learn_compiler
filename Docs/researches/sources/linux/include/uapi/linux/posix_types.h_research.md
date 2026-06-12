# Research: sources/linux/include/uapi/linux/posix_types.h

## Purpose
Provides generic Linux POSIX type definitions and an `fd_set` layout before including architecture-specific POSIX types.

## Important APIs/Data Structures
Defines `__FD_SETSIZE`, `__kernel_fd_set`, and includes `asm/posix_types.h` for architecture-provided kernel-facing typedefs such as ids, times, sizes, and offsets.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_LINUX_POSIX_TYPES_H`, `__FD_SETSIZE`.

## Control Flow
Userspace or other UAPI headers include this file to obtain stable kernel type names; architecture-specific definitions complete the type set after the generic `fd_set` layout.

## Dependencies
Includes `linux/stddef.h` and `asm/posix_types.h`. Direct includes: `linux/stddef.h`, `asm/posix_types.h`. Include guard: `_LINUX_POSIX_TYPES_H`.

## Integration Points
Foundational include for many UAPI headers, libc compatibility code, and direct syscall consumers.

## Risks
Changing `__FD_SETSIZE` or `__kernel_fd_set` layout would break select-style ABI compatibility. Architecture include differences can expose cross-arch build issues.

## Test/Build Signals
Signals include exported-header builds for all architectures, libc header compatibility tests, and compile tests for direct includes of `linux/posix_types.h`.
