# Research: sources/linux/kernel/kcmp.c

## Purpose
`kcmp.c` implements the `kcmp` syscall, which compares selected kernel resources between two tasks without exposing raw kernel pointer ordering to userspace.

## Important APIs/Data Structures
- `SYSCALL_DEFINE5(kcmp, ...)` handles user requests for `KCMP_FILE`, `KCMP_VM`, `KCMP_FILES`, `KCMP_FS`, `KCMP_SIGHAND`, `KCMP_IO`, `KCMP_SYSVSEM`, and `KCMP_EPOLL_TFD`.
- `cookies[KCMP_TYPES][2]` stores per-type random obfuscation parameters.
- `kptr_obfuscate()` xors pointers with a random cookie and multiplies by an odd random value.
- `kcmp_ptr()` returns `0`, `1`, or `2` for equal, less-than, or greater-than after obfuscation.
- `get_file_raw_ptr()` obtains a file pointer from a target task and releases the ref before comparing raw identity.
- `kcmp_epoll_target()` compares a task file against an epoll target file when `CONFIG_EPOLL` is enabled.

## Control Flow
The syscall looks up both PIDs in the caller's PID namespace under RCU, pins both tasks, then locks their `exec_update_lock` semaphores in address order. It checks ptrace access rights for both tasks, dispatches by comparison type, compares the relevant object pointers through `kcmp_ptr()`, unlocks, and drops task references.

For epoll target comparison, it copies a `struct kcmp_epoll_slot` from userspace, gets the source file from task1, gets the epoll file from task2, resolves the target file inside epoll, and compares source and target file identities.

## Dependencies
- PID lookup, task references, ptrace permission checks, and signal `exec_update_lock`.
- File descriptor helpers `fget_task()`/`fput()` and optional epoll helper `get_epoll_tfile_raw_ptr()`.
- SysV semaphore state when `CONFIG_SYSVIPC` is enabled.
- Random initialization via `arch_initcall(kcmp_cookies_init)`.

## Integration Points
- Exposes the userspace `kcmp(2)` ABI for checkpoint/restore and process inspection tools.
- Uses the same permission model as ptrace read access for both compared tasks.
- Optional epoll integration compares file identity against a watched epoll target.

## Risks
- The syscall intentionally returns a sortable but obfuscated order; userspace must not infer real pointer order.
- `get_file_raw_ptr()` releases the file reference before comparison, so the logic depends on task locking and object lifetime assumptions being sufficient for identity comparison.
- Lock ordering uses semaphore address ordering; changes to lock fields or task lifetime rules could introduce deadlock or use-after-free risks.
- Missing config support returns `-EOPNOTSUPP` for epoll or SysV semaphore cases.

## Test/Build Signals
- Built when the syscall is selected for the architecture.
- Runtime checks include `-ESRCH` for missing tasks, `-EPERM` for ptrace denial, `-EBADF` for invalid file descriptors, and `-EINVAL` for unknown comparison types.
- Cookie initialization forces the multiplier odd to preserve uniqueness modulo pointer width.
