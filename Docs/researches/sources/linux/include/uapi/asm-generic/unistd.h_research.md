# Research: sources/linux/include/uapi/asm-generic/unistd.h

## Purpose
This header defines the generic Linux system-call number table and macro expansion hooks for architectures that use the generic syscall ABI. It maps `__NR_*` numbers to kernel handler symbols through `__SYSCALL`, `__SC_3264`, and compat helper macros.

## Important APIs and Data Structures
The main API surface is the ordered set of `__NR_*` syscall numbers, ending with `__NR_syscalls 472` in this file. It includes foundational syscalls for files, memory, signals, process control, networking, IPC, timers, scheduling, security, io_uring, mount APIs, Landlock, LSM attributes, futex2-style calls, xattr-at calls, and newer namespace/file attribute calls.

Key macros include `__SYSCALL(x, y)`, `__SC_3264(_nr, _32, _64)`, `__SC_COMP(_nr, _sys, _comp)`, and `__SC_COMP_3264(...)`. Number aliases such as `__NR3264_fcntl`, `__NR3264_statfs`, `__NR3264_lseek`, `__NR3264_mmap`, and `__NR3264_fadvise64` are remapped at the end to either 64-bit names or 32-bit/compat names.

## Control Flow
The file is a preprocessor-driven table. If a build defines `__SYSCALL` before including it, each syscall number emits a table entry; otherwise only numbers and aliases remain. Conditionals select time32 availability, compat handlers, stat variants, `renameat`, `sync_file_range2`, memory-management syscalls for MMU systems, memfd secret support, and final 32/64 name aliases.

## Dependencies
It includes `asm/bitsperlong.h` for `__BITS_PER_LONG`. It depends on architecture feature macros such as `__SYSCALL_COMPAT`, `__ARCH_WANT_TIME32_SYSCALLS`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_RENAMEAT`, `__ARCH_WANT_SYNC_FILE_RANGE2`, `__ARCH_NOMMU`, and `__ARCH_WANT_MEMFD_SECRET`.

## Integration Points
Architectures include this file to generate syscall number headers, syscall tables, and libc-visible `SYS_*` constants. Kernel syscall dispatch uses the handler symbols named in the table, while libc and direct-syscall users depend on the `__NR_*` values. It also integrates with compat syscall dispatch by selecting `compat_sys_*` handlers when requested.

## Risks
Syscall numbers are permanent ABI. Adding, removing, renumbering, or conditionally exposing entries incorrectly breaks userspace and seccomp filters. Time32/time64 and 32/64 alias selection is high risk because mismatches cause wrong argument layouts. `__NR_syscalls` must stay in sync with the highest assigned syscall number plus one.

## Test and Build Signals
Signals include generated syscall table builds for every generic-ABI architecture, userspace header installation, libc syscall number comparisons, seccomp selftests, syscall ABI tests on 32-bit, 64-bit, and compat tasks, and build failures if a referenced `sys_*` or `compat_sys_*` handler is unavailable for a selected configuration.
