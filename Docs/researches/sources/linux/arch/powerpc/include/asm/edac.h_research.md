# Research: sources/linux/arch/powerpc/include/asm/edac.h

## Purpose
Implements PowerPC's atomic memory scrub primitive for software ECC scrubbing in EDAC.

## Important APIs/data structures
The sole API is `edac_atomic_scrub(void *va, u32 size)`, which iterates over 32-bit words and performs an atomic read/conditional-writeback using `lwarx/stwcx.`.

## Control flow
The function walks the target range word by word. For each word it retries a reservation-based load/store loop until the original value is written back successfully, then issues `isync`.

## Dependencies
Self-contained aside from PowerPC inline assembly and the EDAC expectation that the arch exports `edac_atomic_scrub()`.

## Integration points
Used by the EDAC subsystem when it wants to provoke hardware ECC correction by rereading and rewriting memory safely in the presence of DMA, interrupts, and SMP.

## Risks
The scrub granularity is word-based and assumes the caller passes an appropriate size/range. It is also inherently invasive, because it performs writes to memory locations being scrubbed.

## Test/build signals
Build signals are EDAC compilation on PowerPC. Runtime confidence comes from successful software scrubbing without races or unintended memory corruption.
