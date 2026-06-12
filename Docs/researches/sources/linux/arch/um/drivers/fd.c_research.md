# Research: sources/linux/arch/um/drivers/fd.c

## Purpose
Simple channel backend that binds a UML line directly to an existing host file descriptor.

## Important APIs/data structures
Defines `struct fd_chan`, plus `fd_init`, `fd_open`, and `fd_close`, and exports them as `fd_ops`.

## Control flow
The backend parses `fd:<n>`, stores the numeric descriptor, optionally snapshots termios state for raw mode, returns the same fd to the channel core, and restores the terminal state on close.

## Dependencies
Depends on `chan_user.h`, host termios calls, and `os.h::raw`.

## Integration points
This is the default backend for the main UML console through `CONFIG_CON_ZERO_CHAN` and `fd:0,fd:1`.

## Risks
Because it reuses inherited descriptors, bugs here affect the caller's stdin/stdout terminal state. Raw-mode restore discipline is the sensitive part.

## Test/build signals
Signals are correct startup on stdin/stdout, readable device naming in configuration output, and no terminal corruption after UML exits.
