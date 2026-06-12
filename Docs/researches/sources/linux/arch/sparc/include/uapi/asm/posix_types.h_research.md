# Research: sources/linux/arch/sparc/include/uapi/asm/posix_types.h

## Purpose
Declares SPARC-specific low-level POSIX/kernel scalar types for 32-bit and 64-bit userspace ABIs.

## Important APIs/Data Structures
- 64-bit path defines `__kernel_old_uid_t`, `__kernel_old_gid_t`, `__kernel_suseconds_t`, `__kernel_long_t`, `__kernel_ulong_t`, and `struct __kernel_old_timeval`.
- 32-bit path defines `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_mode_t`, `__kernel_daddr_t`, and `__kernel_old_dev_t`.
- Both paths then include `<asm-generic/posix_types.h>`.

## Control Flow
Pure preprocessor/type-selection flow keyed on `__arch64__`.

## Dependencies
Depends on generic POSIX type definitions after the arch-specific prelude.

## Integration Points
Foundational for nearly every other UAPI structure in this directory, including IPC, stat, termios, and signal-related layouts.

## Risks
Very high ABI sensitivity because these typedefs determine structure layout in many exported interfaces. The comment explicitly warns about userspace namespace and compiler assumptions.

## Test/Build Signals
Build signal is consistent structure sizing across 32-bit and 64-bit SPARC userspace builds.
