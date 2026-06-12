# Research: sources/linux/arch/um/drivers/chan_user.h

## Purpose
Shared host-side channel interface definition.

## Important APIs/data structures
Defines `struct chan_opts` for per-line policy such as announce callback, xterm title, and raw-mode preference, plus `struct chan_ops` for backend vtables. It also declares the backend ops symbols (`fd_ops`, `null_ops`, `port_ops`, `pts_ops`, `pty_ops`, `tty_ops`, `xterm_ops`) and the generic helper entry points.

## Control flow
Backends fill a static `struct chan_ops`, `chan_kern.c` chooses one during parse, and `line.c` plus console drivers pass `struct chan_opts` into backend `init` methods.

## Dependencies
Depends on basic kernel types and `struct tty_port` forward declaration. Its consumers span both host-side and kernel-side UML code.

## Integration points
This header is the main contract between `chan_kern.c` and every backend source listed in this work item.

## Risks
Changing function signatures or the meaning of the `winch` flag requires synchronized edits across all backends and the generic channel core.

## Test/build signals
Compilation of all channel backends is the primary signal. Runtime signals surface when a backend is selected and its vtable callbacks are exercised.
