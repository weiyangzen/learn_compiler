# Research: sources/linux/arch/microblaze/lib/memmove.c

## Purpose
Provides the C fallback implementation of overlap-safe memory movement for MicroBlaze.

## Important APIs/Data Structures
Defines `void *memmove(void *v_dst, const void *v_src, __kernel_size_t c)`.

## Control Flow
The function selects forward copying when the ranges do not overlap dangerously and backward copying when they do. Each direction then uses alignment-aware word copies for bulk data and byte copies for alignment/tail handling.

## Dependencies
Depends on generic string/compiler helpers and exports `memmove`.

## Integration Points
Selected instead of assembly `memmove` when `CONFIG_OPT_LIB_ASM` is disabled.

## Risks
Overlap handling is the key correctness property; any direction-selection mistake becomes silent memory corruption.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL(memmove)` and its selection in the lib makefile.
