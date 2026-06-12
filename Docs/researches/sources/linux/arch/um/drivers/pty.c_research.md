# Research: sources/linux/arch/um/drivers/pty.c

## Purpose
Pseudo-terminal channel backends for both legacy BSD-style PTYs and modern `pts` devices.

## Important APIs/data structures
Defines `struct pty_chan`, `pty_ops`, and `pts_ops`, with `pty_chan_init`, `pty_open`, `pts_open`, and the legacy helper `getmaster`.

## Control flow
Both backends allocate per-channel state, optionally force raw mode, obtain a host PTY master, record the discovered device name, and optionally announce it. The `pts` path uses `get_pty()`/`ptsname()`, while the legacy path scans `/dev/pty*` space and verifies the slave side is accessible.

## Dependencies
Depends on `chan_user.h`, host termios/stat APIs, `os.h::raw`, and UML allocators.

## Integration points
Selectable from `chan_kern.c` through the `pty` or `pts` backend keys and exposed as defaults for serial lines via Kconfig.

## Risks
Legacy PTY enumeration is environment-dependent and can fail noisily on modern hosts without usable `/dev/pty*` nodes. Raw-mode handling and device-name announcements are the sensitive runtime behaviors.

## Test/build signals
Signals are host log messages naming the assigned PTY and successful interactive serial or console sessions through the announced device.
