# Research: sources/linux/arch/sparc/lib/Makefile

## Purpose
This Kbuild manifest selects which SPARC support routines are compiled for `arch/sparc/lib`, splitting the library between `CONFIG_SPARC32` and `CONFIG_SPARC64` and enumerating CPU-specific memcpy/page/atomic helpers.

## Important APIs/Data Structures
- Kbuild variables `lib-y`, `lib-$(CONFIG_SPARC32)`, `lib-$(CONFIG_SPARC64)`, and `obj-*` are the important data structures.
- The file groups generic helpers, VIS/page routines, CPU-tuned copy engines, and a few C objects such as `iomap.o`, `atomic32.o`, and `PeeCeeI.o`.

## Control Flow
Kbuild evaluates the `CONFIG_*` conditionals, appends the matching object files, and hands the final object set to the architecture library build. There is no runtime control flow here; the file controls which implementations even exist in a given kernel image.

## Dependencies
The file depends on the surrounding architecture Kbuild framework and on the naming contract that every listed source produces an object with the same basename. Build-visible context: `# Makefile for Sparc library files..`

## Integration Points
This is the integration hub for the whole folder: it wires generic fallbacks, Niagara/M7/UltraSPARC specializations, checksum helpers, and page routines into the SPARC architecture library.

## Risks
The main risk is configuration drift: if a source file is renamed, split, or given a new object dependency without updating this list, the runtime patching and symbol-selection logic in the rest of the folder can silently fall back or fail to link.

## Test/Build Signals
The source is 55 lines long and exposes 0 locally visible symbol(s). Observable implementation traits in the file are VIS/FPU-assisted paths, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
