# Research: sources/linux/arch/m68k/mac/Makefile

## Purpose
This Kbuild file defines the Macintosh-specific object set for the m68k architecture support directory.

## Important APIs/Data Structures
The key data here is the `obj-y` list: `config.o`, `macints.o`, `iop.o`, `via.o`, `oss.o`, `psc.o`, `baboon.o`, `macboing.o`, and `misc.o`. Those object names represent the platform configuration layer, interrupt fabric, controller drivers, bell support, and generic machine helpers for classic Macintosh hardware.

## Control Flow
There is no runtime control flow. Build-time control flow is simple: Kbuild always includes every listed object whenever the `arch/m68k/mac` directory is selected, so platform capability selection happens inside the compiled sources rather than through conditional object inclusion here.

## Dependencies
The file depends on Linux Kbuild semantics and on the listed source files being present and self-consistent. Because there are no `CONFIG_` conditionals in this Makefile, optional behavior such as CUDA, PMU, or beep support is compiled into these objects through internal preprocessor guards.

## Integration Points
This Makefile is the integration point between generic m68k build logic and Macintosh platform support. Changes here directly alter which low-level init, IRQ, RTC/PRAM, sound, and bus-controller code gets linked into a Macintosh kernel.

## Risks
The declarative structure is simple, but every listed object is unconditional, so a broken file here can fail all Mac builds rather than a subset. Missing an object would silently drop part of the hardware enablement path, while adding duplicates or stale files could cause link conflicts.

## Test/Build Signals
Primary signal is successful compilation and linkage of the `arch/m68k/mac` directory. Any object list change should be reflected in kernel link maps and can affect boot-time initialization logs for Mac model detection, interrupt setup, or peripheral registration.
