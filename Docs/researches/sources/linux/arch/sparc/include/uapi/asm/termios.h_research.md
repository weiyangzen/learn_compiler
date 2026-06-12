# Research: sources/linux/arch/sparc/include/uapi/asm/termios.h

## Purpose
Wraps SPARC termios/tty ioctl interfaces and exports legacy BSD/SunOS terminal structures.

## Important APIs/Data Structures
- Includes `asm/ioctls.h` and `asm/termbits.h` as the main modern interface.
- `struct sgttyb`, `struct tchars`, and `struct ltchars` are exported for kernel or BSD-termios compatibility builds.
- `struct winsize` and legacy `struct termio` remain part of the API.

## Control Flow
Applications and compatibility code include this header to obtain both the modern termios definitions and older tty compatibility layouts used by specific ioctl numbers.

## Dependencies
Depends directly on the SPARC ioctl and termbits headers.

## Integration Points
Complements `asm/ioctls.h` by providing the structure definitions referenced in many tty ioctl encodings.

## Risks
Maintains several legacy layouts simultaneously. Removing or reshaping the old BSD/SunOS structures would break compatibility with old ioctl paths.

## Test/Build Signals
Build signal is consistent tty header compilation across compatibility and modern consumers.
