# Research: sources/linux/arch/xtensa/include/uapi/asm/ioctls.h

## Purpose
- Defines the Xtensa userspace ioctl-number namespace for file, tty, serial, and pty control operations.

## Important APIs/Data Structures
- Exports file-descriptor ioctls such as `FIOCLEX`, `FIONBIO`, and `FIONREAD`.
- Defines the tty and serial ioctl family including `TCGETS*`, `TIOCM*`, `TIOCGSERIAL`, `TIOCSRS485`, `TIOCGPTN`, and ISO7816 controls.

## Control Flow
- The file is declarative; userspace and kernel drivers agree on encoded ioctl numbers and packed bitmasks for modem-control and packet-mode flags.

## Dependencies
- Depends on `asm/ioctl.h` and on forward-declared userspace structure names such as `termios2`, `serial_rs485`, and `serial_iso7816`.

## Integration Points
- Used by tty, serial, and socket-adjacent userspace APIs on Xtensa.

## Risks
- Ioctl numbers are ABI-stable; changing them breaks existing userspace instantly and often silently.

## Test/Build Signals
- Build signal is correct userspace header export and successful compilation of drivers or libc code that references these constants.
