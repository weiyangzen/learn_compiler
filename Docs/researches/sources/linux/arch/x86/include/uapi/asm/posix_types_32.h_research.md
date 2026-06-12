# Research: sources/linux/arch/x86/include/uapi/asm/posix_types_32.h

## Purpose
Defines 32-bit x86 UAPI POSIX scalar types and legacy width choices.

## Important APIs/Data Structures
Important typedefs are `__kernel_mode_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, and `__kernel_old_dev_t` plus the related self-defining macros.

## Control Flow
Declarative only. Userspace ABI consumers inherit these widths when compiling for i386.

## Dependencies
Includes `asm-generic/posix_types.h`.

## Integration Points
Provides the concrete i386 type layer selected by `posix_types.h`.

## Risks
Type-width drift breaks userspace ABI compatibility for structs carrying mode, uid/gid, pid, or old device numbers.

## Test/Build Signals
Build signal is successful 32-bit header preprocessing and compatible libc structure layout.
