# Research: sources/linux/include/uapi/asm-generic/termbits.h

## Purpose
This header defines the generic `termios`, `termios2`, and `ktermios` structures plus terminal control flags, control-character indices, baud encodings, and `tcsetattr()` action constants. It is the core generic tty configuration ABI.

## Important APIs and Data Structures
`tcflag_t` is the flag word type and `NCCS` is 19. `struct termios` carries input, output, control, local flags, line discipline, and control-character array. `struct termios2` and `struct ktermios` add explicit input and output speed fields. Control-character indices include `VINTR`, `VQUIT`, `VERASE`, `VKILL`, `VEOF`, `VTIME`, `VMIN`, `VSTART`, `VSTOP`, `VSUSP`, and extension entries through `VEOL2`.

Flag groups cover input behavior (`IXON`, `IXOFF`, `IUTF8`), output delays and conversions (`ONLCR`, `TABDLY`, `CRDLY`, `XTABS`), control mode (`CBAUD`, `CSIZE`, `CREAD`, parity, hangup, extended baud rates through `B4000000`, `BOTHER`, `CIBAUD`), and local mode (`ISIG`, `ICANON`, `ECHO`, `IEXTEN`, `EXTPROC`). `TCSANOW`, `TCSADRAIN`, and `TCSAFLUSH` select attribute-application timing.

## Control Flow
The header is compile-time only. It includes common definitions, then layers generic structure layouts and additional constants. The `AMDGPU_TILING_*`-style macro complexity is absent here; termios behavior is controlled by tty code interpreting these bit fields at runtime.

## Dependencies
It includes `asm-generic/termbits-common.h` for `cc_t`, `speed_t`, common flags, and common baud constants. It is included by `asm-generic/termios.h` through the architecture `asm/termbits.h` indirection.

## Integration Points
The structures and constants are used by `tcgetattr`, `tcsetattr`, `ioctl(TCGETS/TCSETS*)`, `TCGETS2`/`TCSETS2`, tty line disciplines, serial drivers, pseudo-terminals, shells, terminal emulators, and libc.

## Risks
Structure size, `NCCS`, control-character indices, and bit assignments are ABI-stable. `BOTHER` and explicit speed fields require the `termios2` ioctl path; mixing old `termios` and `termios2` assumptions can lose custom baud rates. Some flags are retained for historical compatibility even if not broadly implemented.

## Test and Build Signals
Signals include libc termios ABI tests, tty ioctl selftests, pseudo-terminal tests, serial custom-baud tests, and build coverage for architectures that include the generic termbits layout.
