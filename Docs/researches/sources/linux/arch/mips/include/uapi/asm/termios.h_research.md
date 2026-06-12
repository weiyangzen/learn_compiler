# Research: sources/linux/arch/mips/include/uapi/asm/termios.h

## Purpose
Adds the older and compatibility-oriented tty UAPI structures on top of `termbits.h`, including `sgttyb`, `tchars`, `ltchars`, `winsize`, and `termio`.

## Important APIs/Data Structures
Important data structures are `struct sgttyb`, `struct tchars`, `struct ltchars`, `struct winsize`, and `struct termio`, plus the `TIOCM_*` modem-control flag constants.

## Control Flow
After importing `asm/termbits.h` and ioctl numbers, the header exposes historic tty structures and modem-line bitmasks that older APIs and compatibility layers still understand.

## Dependencies
Depends on `linux/errno.h`, `asm/termbits.h`, and `asm/ioctls.h`. It is coupled to tty ioctl handlers and userspace code that still uses classic System V or BSD-flavored terminal interfaces.

## Integration Points
Integrated by tty drivers, libc ioctl wrappers, and user applications that read window sizes, manipulate modem control lines, or rely on the old `termio` ABI.

## Risks
The coexistence of modern `termios` and legacy `termio` is deliberate. Any layout drift here would break historical ioctl call sites that still expect 16-bit flag fields and fixed character arrays.

## Test/Build Signals
Build signal is successful inclusion into tty-facing userspace headers. Runtime validation comes from ioctl regression tests and modem-control interactions with serial hardware or emulators.
