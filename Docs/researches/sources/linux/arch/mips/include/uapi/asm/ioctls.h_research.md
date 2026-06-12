# Research: sources/linux/arch/mips/include/uapi/asm/ioctls.h

## Purpose
Defines the MIPS-specific ioctl request numbers for tty, socket, serial, and related subsystems. It is the concrete command-number ABI layered on top of `ioctl.h`.

## Important APIs/Data Structures
Key structs: `struct winsize`, `struct termios`, `struct termios2`, `struct serial_rs485`, `struct serial_iso7816`. Prominent macros/constants: `TCGETA`, `TCSETA`, `TCSETAW`, `TCSETAF`, `TCSBRK`, `TCXONC`, `TCFLSH`, `TCGETS`, `TCSETS`, `TCSETSW`, `TCSETSF`, `TIOCEXCL`.

## Control Flow
Constant and structure declarations only.

## Dependencies
Direct dependencies: `asm/ioctl.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by userspace headers, terminal code, socket control paths, and serial-driver interfaces.

## Risks
ABI visible and broad in scope. Numeric drift breaks existing userspace immediately.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
