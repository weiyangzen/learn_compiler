# Research: sources/linux/arch/arm/kernel/sys_oabi-compat.c

## Purpose
This file implements compatibility wrappers for old ARM OABI userspace running on an EABI kernel, mainly by translating structure layouts and a few ABI-specific syscall conventions.

## Important APIs/data structures
- Stat wrappers: `sys_oabi_stat64()`, `sys_oabi_lstat64()`, `sys_oabi_fstat64()`, `sys_oabi_fstatat64()`, helper `cp_oldabi_stat64()`, `struct oldabi_stat64`.
- File locking wrappers: `sys_oabi_fcntl64()`, `get_oabi_flock()`, `put_oabi_flock()`, `struct oabi_flock64`.
- Epoll wrappers: `sys_oabi_epoll_ctl()`, `epoll_put_uevent()`, `struct oabi_epoll_event`.
- SysV IPC wrappers: `sys_oabi_semtimedop()`, `sys_oabi_semop()`, `sys_oabi_ipc()`, `struct oabi_sembuf`.
- Socket wrappers: `sys_oabi_bind()`, `sys_oabi_connect()`, `sys_oabi_sendto()`, `sys_oabi_sendmsg()`, `sys_oabi_socketcall()`.

## Control flow
Each wrapper translates between OABI and EABI layout rules. Stat and flock wrappers copy kernel structs into packed/aligned OABI equivalents. Epoll wrappers repack event structures and adjust userspace event writes depending on `in_oabi_syscall()`. SysV semaphore wrappers allocate temporary native `struct sembuf` arrays and translate each element before calling common kernel helpers.

Socket-related wrappers mostly apply a narrow compatibility hack for `AF_UNIX` address lengths, reducing 112-byte OABI lengths to 110 so generic validation accepts them. `sys_oabi_socketcall()` dispatches the subset of multiplexed socket operations that need these adjustments and falls back to generic `sys_socketcall()` otherwise.

## Dependencies
- Large dependency surface: VFS stat, file locking, epoll, SysV IPC, networking/socket syscalls, user copy helpers.
- ABI detection via `in_oabi_syscall()`.

## Integration points
- Wired into ARM syscall compatibility tables for legacy OABI binaries.
- Shares generic syscall implementations after repacking arguments or structures.

## Risks
- Compatibility behavior is intentionally narrow and somewhat hacky, especially for socket message name rewriting.
- Structure packing/alignment must stay exact or legacy userspace breaks silently.
- Conditional compilation means some wrappers return `-ENOSYS` or `-EINVAL` when corresponding kernel features are absent.

## Test/build signals
- Config gates include `CONFIG_EPOLL` and `CONFIG_SYSVIPC`.
- Validation requires running legacy OABI binaries that exercise stat, flock, epoll, semaphores, and AF_UNIX socket paths.
