# Research: sources/linux/arch/um/drivers/tty.c

## Purpose
Channel backend that attaches a UML line to a named host tty or pts slave device.

## Important APIs/data structures
Defines `struct tty_chan`, `tty_chan_init`, `tty_open`, and exports them as `tty_ops`.

## Control flow
The backend parses `tty:<path>`, opens the path read-only, write-only, or read-write depending on channel role, optionally switches it to raw mode, and hands the fd to the generic channel core.

## Dependencies
Depends on `chan_user.h`, `os.h`, and host termios handling.

## Integration points
Selectable through `TTY_CHAN` and used by the channel parser in `chan_kern.c`.

## Risks
Because it opens named host terminals directly, bad paths or raw-mode mismanagement are the main failure modes.

## Test/build signals
Signals are correct path parsing, successful open, and working I/O against the chosen host tty device.
