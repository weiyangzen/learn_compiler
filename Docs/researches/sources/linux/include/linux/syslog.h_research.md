# Research: sources/linux/include/linux/syslog.h

## Purpose
Declares kernel syslog action constants and the internal `do_syslog()` entry point used to read, clear, size, and configure printk log access.

## Important APIs/Data Structures
The `SYSLOG_ACTION_*` constants encode close/open/read/read-all/read-clear/clear/console-off/console-on/console-level/size-unread/size-buffer operations. `SYSLOG_FROM_READER` and `SYSLOG_FROM_PROC` identify call sources. `do_syslog(int type, char __user *buf, int count, int source)` performs the operation, and `log_wait` exposes the wait queue for log readers.

## Control Flow
A caller selects an action constant and source, optionally supplies a userspace buffer, and delegates to `do_syslog()`. Readers block or wake through `log_wait` when printk data becomes available.

## Dependencies
The header includes `linux/wait.h` and relies on userspace pointer annotations supplied by broader kernel include context.

## Integration Points
It bridges syscall/proc-style log readers with the printk ring buffer implementation. Console action constants connect userspace syslog control requests to console log-level state.

## Risks
Action numbers are ABI-sensitive. Buffer arguments point to userspace and require implementation-side access checks. Read-clear and clear actions are destructive to log visibility, so authorization and source handling matter.

## Test/Build Signals
Builds should catch enum/constant mismatches through syscall and proc users. Runtime tests should exercise read sizing, unread byte counts, wait queue wakeups, console toggles, and permission checks around clear and level-setting actions.
