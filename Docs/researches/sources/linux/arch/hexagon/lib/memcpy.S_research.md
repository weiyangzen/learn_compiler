# Research: sources/linux/arch/hexagon/lib/memcpy.S

## Purpose
This file provides the primary optimized `memcpy` implementation for Hexagon. It is a large hand-written assembly routine that handles alignment, prologue/epilogue byte counts, and bulk transfers with architecture-tuned register blocking.

## Important APIs/Data Structures
The exported symbol is `memcpy`. The file defines many register-role macros such as `ptr_out`, `ptr_in`, `len`, `ldata0`, `ldata1`, and predicate aliases like `noprolog`, `nokernel`, and `noepilog`, which document the internal transfer state machine.

## Control Flow
The routine classifies the copy by alignment and size, executes a prologue to align transfers when needed, runs a bulk kernel loop for 32-byte chunks, and finishes with a tail epilogue for remaining bytes, halfwords, or words. The large number of labels reflects careful branch structuring around these transfer modes.

## Dependencies
This is self-contained assembly and depends mainly on the Hexagon calling convention and instruction set. Other architecture code and generic kernel code reach it through normal symbol resolution, and the symbol may be exported for modules.

## Integration Points
It is linked in via `arch/hexagon/lib/Makefile` and exported by `kernel/hexagon_ksyms.c`. User-copy helpers and generic kernel routines that rely on `memcpy` all benefit from this implementation.

## Risks
Optimized memcpy code is notoriously brittle: alignment, overlap assumptions, and tail handling bugs cause silent memory corruption. Because this is the default architecture memcpy, any bug has a very wide runtime impact.

## Test/Build Signals
Assembly success is the build signal. Runtime validation should cover varied source/destination alignments, small and large sizes, and stress across page boundaries to ensure the prologue/kernel/epilogue split behaves correctly.
