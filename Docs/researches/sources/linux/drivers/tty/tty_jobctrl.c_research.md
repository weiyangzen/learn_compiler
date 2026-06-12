# Research: sources/linux/drivers/tty/tty_jobctrl.c

## Purpose
`tty_jobctrl.c` implements POSIX controlling-terminal and foreground-process-group behavior for the TTY layer. It handles background read/write checks, attaching and detaching controlling terminals, signaling session leaders and foreground process groups on hangup or disassociation, and job-control ioctls.

## Important APIs/data structures
Important APIs include `__tty_check_change()`, `tty_check_change()`, `proc_clear_tty()`, `tty_open_proc_set_tty()`, `get_current_tty()`, `session_clear_tty()`, `tty_signal_session_leader()`, `disassociate_ctty()`, `no_tty()`, `tty_get_pgrp()`, and `tty_jobctrl_ioctl()`.

Key data structures are `struct tty_struct`, `tty->ctrl.session`, `tty->ctrl.pgrp`, `tty->ctrl.lock`, `struct task_struct`, `current->signal->tty`, `current->signal->tty_old_pgrp`, `struct pid`, session ids, process group ids, and `struct file` access mode.

## Control flow
`__tty_check_change()` verifies whether the current task is allowed to read from, write to, or modify its controlling terminal. If the current process group is not foreground, it sends `SIGTTIN` or `SIGTTOU` unless the signal is blocked or ignored, and returns restart or I/O errors for orphaned or ignored cases.

Controlling TTY assignment happens implicitly in `tty_open_proc_set_tty()` for session leaders opening a readable terminal without an existing controlling TTY, or explicitly through `TIOCSCTTY`. `tiocsctty()` can also let a privileged caller steal a TTY from another session. Disassociation via `TIOCNOTTY`, `no_tty()`, or session leader exit clears process `signal->tty` state and sends `SIGHUP` and `SIGCONT` where required.

Process-group ioctls flow through `tty_jobctrl_ioctl()`: `TIOCGPGRP` returns the foreground pgrp, `TIOCSPGRP` validates session ownership and installs a new pgrp, and `TIOCGSID` returns the controlling session id.

## Dependencies
The file depends on task and signal locking, `tasklist_lock`, RCU pid lookup, TTY krefs, per-tty locking from `tty_mutex.c`, hangup paths in `tty_io.c`, capability checks, user-copy helpers, and POSIX signal semantics.

## Integration points
`tty_io.c` invokes these helpers while opening a TTY, handling hangup, and dispatching job-control ioctls. `tty_ioctl.c` uses `tty_check_change()` before mode changes and flow-control operations. Process exit paths call `disassociate_ctty()` or `no_tty()` to detach sessions from terminals.

## Risks
The sensitive areas are pid reference ownership, tasklist traversal, and lock ordering between `tty->ctrl.lock`, `sighand->siglock`, `tasklist_lock`, and per-tty locks. Incorrect file-mode checks can grant controlling-terminal privileges to write-only opens. Race handling around `tty_old_pgrp` matters because stale pids can cause leaks or duplicate signaling. Session stealing is intentionally privileged and must stay tightly constrained.

## Test/build signals
Runtime coverage should include shell job control, background reads and writes receiving `SIGTTIN`/`SIGTTOU`, `TIOCSCTTY`, `TIOCNOTTY`, `TIOCGPGRP`, `TIOCSPGRP`, `TIOCGSID`, session leader exit, pty and non-pty hangups, and privileged versus unprivileged controlling-TTY stealing.
