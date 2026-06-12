# Research: sources/linux/arch/riscv/lib/memmove.S

## Purpose
Implements overlap-safe memory copying for RISC-V, with forward/reverse byte, co-aligned, and misaligned fixup bulk-copy paths.

## Important APIs/data structures
- `__memmove` with aliases for `memmove`.
- Internal labels for forward/reverse byte copy, co-aligned copy, and misaligned fixup copy.

## Control flow
- Early exit handles zero-length or identical-source/destination cases.
- Copies shorter than `2 * SZREG` use byte copy only.
- Direction is selected by comparing source and destination addresses.
- If source and destination are co-aligned, the code performs simple forward/reverse machine-word copies after aligning the destination.
- Otherwise it uses shift/or fixup loops that reconstruct aligned destination words from misaligned source words.

## Dependencies
- Assembly-only implementation; note in comments that current shift directions assume little-endian behavior.

## Integration points
- Used wherever overlap-safe copying is required inside the kernel.

## Risks
- Comment explicitly states the implementation is currently little-endian specific.
- The misaligned fixup paths are subtle and sensitive to off-by-one errors in direction, alignment, and breakpoint calculations.

## Test/build signals
- Build signal is unconditional inclusion.
- Runtime signal is correct behavior across all overlap patterns, especially reverse-copy and misaligned overlapping regions.
