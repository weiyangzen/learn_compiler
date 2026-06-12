# Research: sources/linux/include/linux/compat.h

## Purpose
Provides the generic 32-bit compatibility ABI layer used by 64-bit kernels and architecture-specific compat syscall paths. It defines compat-sized user ABI structures, syscall declaration macros, conversion helpers, signal/time/resource layouts, and a large set of `compat_sys_*` prototypes.

## Important APIs/Data Structures
Key types include `compat_iovec`, `compat_stack_t`, `compat_sigset_t`, `compat_sigaction`, `compat_siginfo_t`, `compat_rlimit`, `compat_flock`, `compat_flock64`, `compat_rusage`, `compat_sigevent_t`, `compat_ifreq`, `compat_robust_list_head`, and `compat_keyctl_kdf_params`. `COMPAT_SYSCALL_DEFINE0..6` and `COMPAT_SYSCALL_DEFINEx` create sign-extending syscall wrappers around `__do_compat_sys*`. Helper APIs include signal info copying, compat sigset get/put paths, ptrace helpers, altstack helpers, bitmap conversion, `compat_ptr()`, `ptr_to_compat()`, and `in_compat_syscall()`.

## Control Flow
Compat syscall implementations are declared through macros that produce an exported `compat_sys_*` ABI entry, a sign-extending `__se_compat_sys*` wrapper, and an inline worker. User data flows through compat-width structures and explicit `copy_to_user()`, `copy_from_user()`, or unsafe usercopy helpers. Architecture config selects whether generic prototypes are visible or replaced by architecture syscall wrappers.

## Dependencies
This header depends on generic kernel ABI headers for time, stat, semaphores, sockets, interfaces, filesystems, AIO, user access, and syscall numbering, plus architecture headers `asm/compat.h`, `asm/siginfo.h`, and `asm/signal.h`. Many layouts are shaped by architecture macros such as `__ARCH_HAS_SWAPPED_SIGINFO`, `__ARCH_HAS_SA_RESTORER`, and compat syscall selection macros.

## Integration Points
The syscall table, signal delivery, ptrace, networking ioctls, file locking, futex robust lists, POSIX timers, AIO, and time32/time64 syscall compatibility paths rely on these declarations. Kernel code that needs compat behavior should call `kcompat_sys_*` or conversion helpers instead of directly invoking `compat_sys_*`.

## Risks
This is ABI-sensitive code: padding, field order, endian handling, pointer truncation, and 64-bit alignment rules must match historical userspace exactly. Wrapper mistakes can sign-extend arguments incorrectly. Direct calls into `compat_sys_*` can bypass expected syscall-entry conversions. Big-endian sigset conversion and optional x32 or old-sigaction layouts are especially regression-prone.

## Test/Build Signals
Build coverage should include a 64-bit architecture with `CONFIG_COMPAT=y`, an architecture using `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, and at least one `CONFIG_COMPAT=n` build. Runtime signals come from 32-bit userspace syscall tests for signals, ptrace, file I/O, networking ioctls, time32/time64 paths, bitmask syscalls, and pointer round-tripping.
