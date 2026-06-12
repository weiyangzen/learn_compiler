# Research: sources/linux/include/uapi/asm-generic/termios.h

## Purpose
This header provides the generic terminal ioctl-facing wrappers around termbits and ioctl numbers. It defines window-size reporting, legacy `struct termio`, and modem-control line constants for userspace.

## Important APIs and Data Structures
`struct winsize` carries terminal rows, columns, and pixel dimensions. `struct termio` is the older compact terminal settings layout with `NCC` set to 8 control characters. Modem-control constants include `TIOCM_LE`, `TIOCM_DTR`, `TIOCM_RTS`, `TIOCM_CTS`, `TIOCM_CAR`, `TIOCM_RNG`, `TIOCM_DSR`, aliases `TIOCM_CD` and `TIOCM_RI`, plus `TIOCM_OUT1`, `TIOCM_OUT2`, and `TIOCM_LOOP`.

## Control Flow
There is no runtime control flow. The header includes architecture-selected termbits and ioctls, then declares structures and constants.

## Dependencies
It includes `asm/termbits.h` and `asm/ioctls.h`, which are architecture include paths that may resolve to generic headers or architecture-specific variants. It depends on the tty ioctl command numbers coming from `ioctls.h`.

## Integration Points
`winsize` is used by `TIOCGWINSZ`/`TIOCSWINSZ` and terminal resize handling. `termio` supports legacy ioctl paths. Modem bits are used by serial drivers and ioctls such as `TIOCMGET`, `TIOCMSET`, `TIOCMBIS`, and `TIOCMBIC`.

## Risks
The header comments warn that most architectures historically copied x86 termios code, and new architectures should use the generic version while avoiding ABI changes. The legacy `termio` layout and modem-bit values are fixed ABI. Pixel dimensions in `winsize` may be zero or advisory depending on terminal implementation.

## Test and Build Signals
Signals include tty and pty ioctl tests, window-size propagation tests, serial modem-control tests, and architecture UAPI build checks that confirm `asm/termbits.h` and `asm/ioctls.h` resolve correctly.
