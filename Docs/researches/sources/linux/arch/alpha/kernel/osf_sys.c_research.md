# Research: sources/linux/arch/alpha/kernel/osf_sys.c

## Purpose
This file implements Alpha OSF/1 compatibility syscalls. It translates legacy OSF ABI structures, calling conventions, and semantic quirks into current Linux kernel helpers for memory management, directory iteration, stat/statfs, mounts, process info, floating-point control, time APIs, resource usage, priority, and a handful of Alpha-specific return conventions.

## Important APIs/Data Structures
- Compatibility syscall entry points such as `osf_brk`, `osf_getdirentries`, `osf_mmap`, `osf_stat*`, `osf_mount`, `osf_sigstack`, `osf_sysinfo`, `osf_getsysinfo`, `osf_setsysinfo`, `osf_gettimeofday`, `osf_select`, `osf_wait4`, `old_adjtimex`, and more.
- ABI translation structs: `osf_dirent`, `osf_stat`, `osf_statfs`, `osf_statfs64`, `timeval32`, `itimerval32`, `rusage32`, `timex32`, plus property-list argument unions.
- Conversion helpers: `linux_to_osf_stat()`, `linux_to_osf_statfs()`, `linux_to_osf_statfs64()`, `get_tv32()`, `put_tv32()`, `put_tv_to_tv32()`, `jiffies_to_timeval32()`.
- Address-space helper `arch_get_unmapped_area()` for OSF loader expectations.

## Control Flow
Most syscalls are thin wrappers that copy OSF user arguments into kernel-native structs, call a Linux helper, then translate results back to OSF layout. Examples include directory iteration through `iterate_dir()` with `osf_filldir()`, stat/statfs conversion helpers, and mount-type dispatch in `osf_mount()` that remaps UFS/CDFS/PROCFS numeric types to Linux filesystem names. Floating-point compatibility operations are multiplexed through `osf_getsysinfo()` and `osf_setsysinfo()`, which expose or mutate thread IEEE state and UAC bits. Time/resource APIs convert between 32-bit OSF timeval-based types and Linux `timespec64`/`rusage`. Some syscalls also rely on Alpha-specific register return conventions, such as storing secondary results in `current_pt_regs()->r20` for `getxuid`, `getxgid`, `getxpid`, and `alpha_pipe`.

## Dependencies
- Broad generic kernel syscall/VFS/MM/time headers.
- Alpha-specific FP, sysinfo, thread-info, HWRPB, processor, and I/O headers.
- Low-level helpers such as `force_successful_syscall_return()` and `current_pt_regs()` from the architecture core.

## Integration Points
- Tied directly to the Alpha syscall table and syscall-return ABI implemented in `entry.S`.
- Uses generic Linux helpers for VFS, mmap, mount, timekeeping, select, wait, and adjtimex.
- Shares floating-point and thread-status state with Alpha FP/trap code.
- `sethae` integrates with the Alpha saved register frame by writing `current_pt_regs()->hae`.

## Risks
- Compatibility code spans many ABI domains; a mistake in one structure layout silently corrupts user-visible behavior.
- Several interfaces are intentionally partial or heuristic, such as property-list support and UFS mount translation to ext2.
- Some syscalls preserve OSF quirks that are surprising in Linux, for example success/error signaling and address-allocation preferences for the OSF loader.
- Time/resource conversions rely on 32-bit OSF `time_t` semantics and can overflow or truncate if mishandled.

## Test/Build Signals
- Build signals: very broad header surface and many `SYSCALL_DEFINE` entry points make compile/link integration with Alpha syscall tables important.
- Runtime signals: compatibility application behavior, translated errno/return registers, and occasional printk warnings for unsupported mount/sysinfo operations.
- No dedicated tests are in the file; real validation is running OSF/1 compatibility workloads on Alpha and checking syscall semantics.
