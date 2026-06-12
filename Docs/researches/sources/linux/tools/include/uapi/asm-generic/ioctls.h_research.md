# Research: sources/linux/tools/include/uapi/asm-generic/ioctls.h

## Purpose

`asm-generic/ioctls.h` defines generic terminal and socket-style ioctl command numbers for user-space tools.

## Important APIs and Data Structures

Important macros include `TCGETS`, `TCSETS`, `TIOCGWINSZ`, `TIOCSWINSZ`, `TIOCSPGRP`, `FIONREAD`, `FIONBIO`, `TIOCGPTN`, `TIOCSPTLCK`, `TIOCGPTPEER`, packet-mode constants, and many other `TIOC*`/`FIO*` command values.

## Control Flow

There is no runtime flow. Some constants are plain numbers while others are built with ioctl encoding macros such as `_IOR`, `_IOW`, `_IOWR`, and `_IO`.

## Dependencies

The header includes `<linux/ioctl.h>` for ioctl encoding macros.

## Integration Points

nolibc `unistd.h` uses `TIOCSPGRP` through `tcsetpgrp()`, and tools can use this header for terminal control constants.

## Risks

Ioctl numbers are ABI contracts. Architecture-specific ioctl layouts may override generic definitions, so consumers must include the correct asm path for their target.

## Test and Build Signals

Signals include compile tests for terminal ioctl constants, pty/tty runtime smoke tests, and architecture builds that select either generic or arch-specific ioctl headers.
