# Research: sources/linux/arch/sh/include/asm/io_noioport.h

## Purpose
Provides the SH fallback I/O layer for systems without legacy I/O port space.

## Important APIs/Data Structures
- Primary callable routines include `inb`, `inw`, `inl`, `outb`, `outw`, `outl`, `ioport_unmap`, `insb`, ....
- Important macros and constants include `__ASM_SH_IO_NOIOPORT_H`.

## Control Flow
- The file's executable flow is concentrated in `inb`, `inw`, `inl`, `outb`, `outw`, `outl`, ..., which are the main entry points other SH code reaches.
- Accessor calls are usually inlined into drivers or platform code, so ordering, aliasing, and accessor width are all decided by this header's definitions.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Platform setup and drivers consume these I/O abstractions to reach SH memory-mapped or trapped devices with the right ordering.

## Risks
- I/O accessor mismatches can reorder or mis-size device transactions and are hard to validate without target hardware.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `inb`, `inw`, `inl`, `outb`, `outw`, `outl`, ....
- Driver probe and device I/O on the corresponding SH platform are the practical validation path for these accessors or register definitions.
- File shape signal: this header is 79 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
