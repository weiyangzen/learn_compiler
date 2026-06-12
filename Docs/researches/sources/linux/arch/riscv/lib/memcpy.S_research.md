# Research: sources/linux/arch/riscv/lib/memcpy.S

## Purpose
Provides the hand-written RISC-V `memcpy` implementation with byte and word-copy fast paths.

## Important APIs/data structures
- `__memcpy` with weak/PI aliases for `memcpy`.
- Uses `SZREG`-sized loads/stores and a 16-word unrolled bulk loop.

## Control flow
- Small copies or mismatched source/destination low bits use a byte-oriented path.
- Otherwise the code byte-copies until alignment, bulk-copies 16 machine words per iteration, then finishes with either aligned 32-bit copies or byte copies for the tail.

## Dependencies
- Only assembly calling convention and `SZREG` macros; no external helpers.

## Integration points
- Core architecture memcpy routine used widely across the kernel.

## Risks
- Optimized path assumes non-overlapping semantics; callers needing overlap safety must use `memmove`.
- Tail fast path mixes machine-word and 32-bit logic, so ABI-width assumptions must stay consistent.

## Test/build signals
- Build signal is unconditional inclusion from the arch lib Makefile.
- Runtime signal is correctness across small, aligned, misaligned, and large non-overlapping copies.
