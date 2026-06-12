# Research: sources/linux/include/uapi/asm-generic/termbits-common.h

## Purpose
This header defines the termios typedefs and constants that are common across generic terminal ABI variants. It supplies shared flag bits, standard low baud rates, and `tcflow()`/`tcflush()` action values.

## Important APIs and Data Structures
The typedefs are `cc_t` for control characters and `speed_t` for baud rates. Input flags include break, parity, CR/NL conversion, stripping, and flow-restart controls. Output flags include post-processing and CR/NL/fill behavior. Common baud constants run from `B0` through `B38400`, with `EXTA` and `EXTB` aliases. High control flags include `ADDRB`, `CMSPAR`, and `CRTSCTS`, while `IBSHIFT` relates output and input baud encodings. `TCOOFF`, `TCOON`, `TCIOFF`, `TCION`, `TCIFLUSH`, `TCOFLUSH`, and `TCIOFLUSH` are used by terminal control functions.

## Control Flow
There is no runtime flow. The file is a flat set of typedefs and macro constants guarded by an include guard.

## Dependencies
The header has no includes. It is included by `asm-generic/termbits.h`, which adds the full `struct termios` layouts and architecture-level flag constants.

## Integration Points
These constants are consumed by libc `termios` APIs, tty drivers, serial drivers, pseudo-terminal handling, and ioctl paths such as `TCGETS`, `TCSETS`, `TCXONC`, and `TCFLSH` through the surrounding termios headers.

## Risks
The numeric flag values are userspace ABI. Changing them would break terminal configuration tools, shells, serial applications, and libc. Some flags are not universally meaningful for all tty devices, so callers must tolerate ignored settings.

## Test and Build Signals
Signals include UAPI header compilation, termios structure/constant checks in libc, tty selftests, pseudo-terminal tests, and serial loopback or console tests that exercise flow control and flush behavior.
