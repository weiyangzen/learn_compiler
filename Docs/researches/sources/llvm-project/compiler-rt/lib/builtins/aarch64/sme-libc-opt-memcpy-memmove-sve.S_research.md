# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-libc-opt-memcpy-memmove-sve.S

## Purpose
Implements optimized SVE-enabled AArch64 assembly for SME streaming-compatible `memcpy`/`memmove` helpers.

## Important APIs/Data Structures
Exports `__arm_sc_memcpy` and aliases `__arm_sc_memmove` when `__ARM_FEATURE_SVE` is defined. It uses vector registers `q0`-`q7`, scalable vector length via `cntb`, and pointer/count register aliases.

## Control Flow
Small and medium copies use fixed 16-byte vector chunks. Long copies align and loop in vector-length-derived blocks, selecting forward or backward copy based on overlap. Tail labels copy from start or end so all requested bytes are covered exactly once.

## Dependencies
Includes `../assembly.h` and requires SVE assembler/target support. It complements the non-SVE optimized implementation.

## Integration Points
Integrated as the SVE-selected implementation of `__arm_sc_memcpy`/`__arm_sc_memmove`, preserving the same ABI and return convention as the C fallback and non-SVE assembly.

## Risks
Risks include scalable-vector-length assumptions, overlap path bugs, unaligned vector load/store behavior, and ensuring the function remains streaming-compatible with SME callers.

## Test/Build Signals
Build signals are `__ARM_FEATURE_SVE` and assembler support for SVE instructions. Tests should run at multiple vector lengths where possible, with overlap, unaligned, zero, small, medium, and long ranges.
