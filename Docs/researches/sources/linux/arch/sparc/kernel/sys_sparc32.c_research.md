# Research: sources/linux/arch/sparc/kernel/sys_sparc32.c

## Purpose
This file implements SPARC64 compatibility syscalls for 32-bit user space. It converts 32-bit argument layouts and data structures into native kernel forms for file size, stat, signal-action, and large-offset I/O syscalls.

## Important APIs/data structures
- Large-offset compat syscalls: `compat_sys_truncate64`, `compat_sys_ftruncate64`, `compat_sys_pread64`, `compat_sys_pwrite64`, `compat_sys_readahead`, `compat_sys_fadvise64`, `compat_sys_fadvise64_64`, `compat_sys_sync_file_range`, `compat_sys_fallocate`.
- Stat conversion helpers: `cp_compat_stat64()`, `compat_sys_stat64`, `compat_sys_lstat64`, `compat_sys_fstat64`, `compat_sys_fstatat64`.
- Signal compatibility: `compat_sys_sparc_sigaction`, `compat_sys_rt_sigaction`.
- Key structures: `struct compat_stat64`, `struct compat_old_sigaction`, `struct compat_sigaction`, `struct k_sigaction`.

## Control flow
- The offset-based syscalls reconstruct `u64` or `loff_t` values from high/low 32-bit halves and pass them to the generic `ksys_*` helpers.
- `cp_compat_stat64()` explicitly copies each `kstat` field into the compat userspace layout, including device encoding, uid/gid munging, timestamps, and required padding fields.
- The compat `stat64` family first obtains a native `kstat` via VFS helpers and then serializes it through `cp_compat_stat64()`.
- Compat signal-action handling converts 32-bit function pointers and signal sets into a native `k_sigaction`, calls `do_sigaction()`, and converts the old action back on return.

## Dependencies
- Generic VFS and syscall helpers such as `ksys_truncate`, `vfs_stat`, and `do_sigaction`.
- Linux compat infrastructure and SPARC compat signal definitions.
- User-access helpers for field-by-field marshaling.

## Integration points
- Declared in `systbls.h` and selected from the generated compat syscall tables.
- Bridges 32-bit user ABI expectations to the 64-bit kernel implementation, especially for filesystem metadata and signal ABI correctness.

## Risks
- Field-by-field marshaling is error-prone; any mismatch in padding, device encoding, or timestamp width breaks userspace ABI.
- The file mixes many unrelated compat paths, so regressions can surface in legacy 32-bit apps far from the modified syscall.
- `COMPAT_SYSCALL_DEFINE3(sparc_sigaction)` assumes the syscall number/passed signal encoding uses negated signals, mirroring native SPARC oddities.

## Test/build signals
- Build signals come from compat-only types and macros; this code is relevant when `CONFIG_COMPAT` is enabled on SPARC64.
- Runtime signals include successful execution of 32-bit binaries using large files, `stat64`, and realtime signal APIs.
- ABI regressions would typically appear in userspace tests rather than kernel logs.
