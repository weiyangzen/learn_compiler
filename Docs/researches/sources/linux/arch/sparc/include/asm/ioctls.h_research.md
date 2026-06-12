# Research: sources/linux/arch/sparc/include/asm/ioctls.h

## Purpose
Bridges SPARC internal ioctl names to the UAPI-provided numeric definitions for a small legacy tty ioctl set.

## Important APIs/Data Structures
- Includes `<uapi/asm/ioctls.h>`.
- Defines aliases such as `TIOCGETC`, `TIOCGETP`, `TIOCGLTC`, `TIOCSLTC`, `TIOCSETP`, `TIOCSETN`, and `TIOCSETC`.

## Control Flow
There is no runtime logic; preprocessing maps the public names to the underlying `__TIOC*` constants so kernel code can use familiar tokens without duplicating numeric values.

## Dependencies
- Entirely depends on the UAPI header for actual constant values.

## Integration Points
TTY and compat code that still references these legacy identifiers gets its architecture-correct values through this wrapper.

## Risks
Alias-only headers are easy to neglect; if UAPI names change or diverge, kernel-internal references silently break at compile time or semantic level.

## Test/Build Signals
Build signal is code using these symbols compiling without local redefinitions. Runtime signal is ioctl ABI compatibility with SPARC user space.
