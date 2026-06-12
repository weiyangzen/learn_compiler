# Research: sources/linux/arch/loongarch/lib/memcpy.S

## Purpose
This file implements the LoongArch `memcpy`/`__memcpy` routines, with both generic bytewise and fast unaligned-capable assembly paths.

## Important APIs/Data Structures
Important symbols are `memcpy`, `__memcpy`, `__memcpy_generic`, `__memcpy_small`, and `__memcpy_fast`. The top-level symbol is marked `NOKPROBE` and exported.

## Control Flow
The entry point is patched by `ALTERNATIVE` to choose the generic or fast path based on `CPU_FEATURE_UAL`. The generic path copies bytes linearly. The fast path handles short copies via a computed jump table and long copies by saving leading/trailing 8-byte chunks, aligning the destination upward, bulk-copying 64-byte blocks, then handling 32/16/8-byte tails.

## Dependencies
It depends on alternative patching, low-level ABI macros, and the CPU feature bit for hardware unaligned access. It also assumes `.noinstr.text` placement for low-level use.

## Integration Points
This is the architecture implementation of the standard kernel memory copy primitive and is used pervasively throughout the kernel when the arch override is selected.

## Risks
The fast path is optimized but assumes overlap is not allowed, leaving overlap handling to `memmove`. Any bug in leading/trailing chunk handling would silently corrupt memory on common paths.

## Test/Build Signals
Exports and `NOKPROBE` annotations must assemble and link correctly. Runtime validation includes correctness across all sizes and alignments on CPUs with and without `CPU_FEATURE_UAL`.
