# Research: sources/gcc/libgm2/libm2pim/termios.cc

## Purpose
This file wraps the POSIX `termios` API for GNU Modula-2. It exposes terminal attribute allocation, baud-rate helpers, `tc*` operations, and a large portable enum-based interface for reading or mutating individual flag and control-character slots.

## Important APIs/Data Structures
The central data structure is `struct termios`, treated as an opaque heap allocation returned by `InitTermios` and released by `KillTermios`. Two exported enums define the portable indexing scheme: `ControlChar` names entries in `c_cc`, while `Flag` names input, output, control, local, and baud-rate properties. Key APIs include `cfgetospeed`, `cfgetispeed`, `cfsetospeed`, `cfsetispeed`, `cfsetspeed`, `tcgetattr`, `tcsetattr`, `cfmakeraw`, `tcsendbreak`, `tcdrain`, `tcflushi`, `tcflusho`, `tcflushio`, `tcflowoni`, `tcflowoffi`, `tcflowono`, `tcflowoffo`, `GetFlag`, `SetFlag`, `GetChar`, `SetChar`, `tcsnow`, `tcsflush`, and `tcsdrain`. Internally, `doSetUnset` centralizes bit-setting for many flag updates.

## Control Flow
The file is compiled in two layers. When `HAVE_TERMIOS_H` is available, it allocates zeroed `termios` structs, forwards standard `cf*`/`tc*` calls to libc, and translates enum requests through very large `switch` statements in `GetFlag`, `SetFlag`, `GetChar`, and `SetChar`. Each case is individually guarded by the corresponding platform macro (`IGNBRK`, `CS8`, `VINTR`, etc.), returning `true` when the platform supports the requested setting and `false` otherwise. Some utility wrappers expose the `TCSANOW`, `TCSADRAIN`, and `TCSAFLUSH` constants, while unsupported flow/flush constants return `1`. If `HAVE_TERMIOS_H` is absent, all of the substantive termios wrapper API disappears and only the gm2 lifecycle registration remains.

## Dependencies
The file depends on `config.h`, `m2rts.h`, standard C headers, optional `_XOPEN_SOURCE` exposure through `TERMIOS_NEEDS_XOPEN_SOURCE`, `<sys/types.h>`, and `<termios.h>`. Its behavior is highly controlled by compile-time feature macros for every flag and control-character constant it exposes.

## Integration Points
This module is the terminal-control boundary for libm2pim. Modula-2 code can treat the exported enums as a stable contract while the wrapper maps them onto whatever subset of `termios` the host platform supports. Registration under the `"termios"` module name makes it available through the normal gm2 runtime module discovery path.

## Risks
The file is heavily macro-driven and extremely large, which raises maintenance risk and makes unsupported-platform behavior subtle. Many calls degrade by returning `false` or `1` rather than surfacing a structured capability error, so callers must check return values carefully. Several wrapper names intentionally mirror libc names; the prefixed export macros prevent symbol collisions, but the source is easy to misread because the wrapper bodies call same-named libc functions. On platforms without `<termios.h>`, the module still registers but provides none of the substantive API surface defined in the main branch.

## Test/Build Signals
Build success depends on the presence of `<termios.h>` and the relevant terminal constants for the target. Good runtime coverage would exercise read-modify-write cycles through `GetFlag`/`SetFlag` and `GetChar`/`SetChar`, as well as raw-mode transitions and `tcsetattr` round-trips on a real tty. There are no direct tests in this file; the observable signals are successful compilation of the enabled cases and constructor-based module registration.
