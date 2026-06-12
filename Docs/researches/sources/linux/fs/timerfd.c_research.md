# Research: sources/linux/fs/timerfd.c

## Purpose
`timerfd.c` implements the timerfd API: timers represented as file descriptors backed by anonymous inodes. It supports monotonic, realtime, boottime, and alarm clocks; poll/read delivery of expirations; setting and querying timers; checkpoint/restore tick injection; and cancellation when realtime clock changes.

## Important APIs/data structures
The core object is `struct timerfd_ctx`, containing either `struct hrtimer` or `struct alarm`, interval `tintv`, clock offset `moffs`, wait queue, tick count, clock ID, expiration flag, settime flags, RCU head, cancel-list node, and cancel lock. Syscalls include `timerfd_create`, `timerfd_settime`, `timerfd_gettime`, and 32-bit time variants. File operations include release, poll, read_iter, fdinfo show, and optional ioctl.

## Control flow
`timerfd_create()` validates flags and clock ID, checks `CAP_WAKE_ALARM` for alarm clocks, initializes the context and timer backend, records the current monotonic-to-realtime offset, and returns an anonymous inode file. `do_timerfd_settime()` validates the new spec, verifies the fd, configures cancel-on-set participation, cancels any active timer, reports the old spec, then calls `timerfd_setup()` to initialize and arm the backend. Timer callbacks call `timerfd_triggered()`, which increments `ticks`, marks `expired`, and wakes pollers.

`timerfd_read_iter()` waits for nonzero ticks unless nonblocking, handles `ECANCELED` if the realtime clock changed, returns the accumulated tick count, and lazily forwards/restarts periodic timers. `do_timerfd_gettime()` also advances expired periodic timers before reporting remaining time.

## Dependencies
The file depends on hrtimer, alarmtimer, wait queues, anon inodes, poll, fd helpers, time namespaces, capabilities, RCU list handling, checkpoint/restore ioctl support, and compat time conversion helpers.

## Integration points
Timekeeping calls `timerfd_clock_was_set()` or `timerfd_resume()` to cancel affected realtime absolute timers. User space integrates through fd operations: `read`, `poll`/`epoll`, ioctl, `/proc` fdinfo, and the timerfd syscalls.

## Risks
Cancellation-on-set uses a global RCU list plus per-context locking; races with release, settime, and clock changes are delicate. Periodic timers are intentionally rearmed lazily from read/gettime to avoid callback-side denial-of-service behavior. Alarm clocks require capability checks both at create and settime. Read returns must distinguish ticks from cancellation.

## Test/build signals
Signals include timerfd syscall tests, epoll readiness, periodic overrun counts, nonblocking reads, absolute realtime cancellation, suspend/resume behavior, alarm-clock permission checks, fdinfo output, and compat 32-bit time tests.
