# Research: sources/linux/arch/sparc/include/uapi/asm/ioctls.h

## Purpose
Exports the SPARC tty/file ioctl number table, including SunOS compatibility aliases and Linux-specific serial/pty extensions.

## Important APIs/Data Structures
- TTY config ioctls such as `TCGETS`, `TCSETS*`, `TCGETS2`, `TCSETS2*`, and terminal-mode operations such as `TIOCGETD`, `TIOCSETD`, `TIOCSWINSZ`, `TIOCGWINSZ`, `TIOCGPGRP`, `TIOCSPGRP`, `TIOCGPTN`, and `TIOCGPTPEER`.
- File-descriptor ioctls `FIOCLEX`, `FIONBIO`, `FIONREAD`, and `FIOQSIZE`.
- Packet-mode flags `TIOCPKT_*` for PTY packet mode.
- Numerous `__TIOC*` SunOS-specific compatibility codes are intentionally kept but prefixed to discourage false feature detection.

## Control Flow
Userspace and drivers exchange these encoded command numbers through `ioctl(2)`. The header distinguishes native Linux commands from SunOS-compatibility leftovers and explicitly documents that unsupported SunOS numbers are double-underscored.

## Dependencies
Depends on `<asm/ioctl.h>` and the termios structures referenced by the macros.

## Integration Points
Consumed by TTY, PTY, and serial subsystems, plus userspace terminal tooling and compatibility layers.

## Risks
ABI stability is high priority. The coexistence of native and intentionally unsupported SunOS numbers makes feature probing tricky. Structures referenced by these macros must remain layout-compatible with the ABI selected by `asm/termbits.h` and `asm/termios.h`.

## Test/Build Signals
Build signal is consistent ioctl macro expansion across TTY and serial code. Runtime validation is terminal and PTY ioctl behavior.
