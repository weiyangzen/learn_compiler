# Research: sources/linux/arch/um/drivers/chan_user.c

## Purpose
Host-side utility layer for UML channel backends. It supplies generic read/write/window-size helpers and the per-terminal SIGWINCH relay thread used by primary console-like channels.

## Important APIs/data structures
Important helpers are `generic_read`, `generic_write`, `generic_console_write`, `generic_window_size`, and `register_winch`. `struct winch_data`, `winch_thread`, and `winch_tramp` implement the host helper thread that converts host `SIGWINCH` events into UML IRQ notifications.

## Control flow
The generic helpers wrap libc or OS I/O and normalize `EAGAIN`, `EINTR`, and EOF handling into UML-style return codes. `register_winch` checks whether a tty is eligible, spawns the helper thread when needed, then hands the resulting notification fd to `register_winch_irq` in `line.c`.

## Dependencies
Depends on host libc calls, `os.h` helpers such as `run_helper_thread` and `os_pipe`, plus the TTY-side registration entry point declared in `chan_user.h` and defined in `line.c`.

## Integration points
Used by nearly every channel backend for the common I/O methods, and by `chan_kern.c` when primary channels want resize notifications.

## Risks
The helper thread deliberately blocks almost every signal and creates its own session/controlling tty. That setup is fragile but necessary; small changes can strand FDs, break SIGWINCH delivery, or keep host ttys open after device teardown.

## Test/build signals
Signals are correct nonblocking semantics for reads and writes, console newline rendering through `generic_console_write`, and visible resize propagation into UML shells or login prompts.
