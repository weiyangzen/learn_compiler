# Research: sources/linux/arch/x86/entry/vdso/vdso64/vgetrandom-chacha.S

## Purpose
Implements a stackless SSE2 ChaCha20 block function used by the x86 vDSO `getrandom` fast path.

## Important APIs/Data Structures
The exported function is `__arch_chacha20_blocks_nostack`. It takes output, key, counter, and block-count arguments in the standard x86-64 calling convention and uses only XMM registers plus a few GPRs, with the ChaCha constant stored in a read-only `CONSTANTS` object.

## Control Flow
The function initializes the ChaCha state from the constant, key, and counter, then loops over `nblocks`, performing ten double-round permutations per block with SSE2 shifts, xors, adds, and shuffles. After writing each 64-byte block it increments the counter, repeats until done, stores the final counter, and zeroes sensitive XMM state before returning.

## Dependencies
Depends on x86-64 assembly conventions, SSE2 availability implied by the ABI baseline used for the vDSO build, and the higher-level vDSO `getrandom` code that invokes it.

## Integration Points
This is the architecture-specific cryptographic primitive behind `vdso64/vgetrandom.c` and the generic included `lib/vdso/getrandom.c`. Keeping it stackless matters because the vDSO wants a cheap, low-overhead userspace helper with minimal unwind and spill behavior.

## Risks
Cryptographic assembly is correctness-sensitive and hard to review. Any mistake in round operations, counter handling, or register cleanup would produce biased output or state leakage. Because it is in the vDSO, bugs would affect a very widely used user-visible fast path.

## Test/Build Signals
Build signals are successful assembly and linkage into the 64-bit vDSO. Runtime signals are correct `getrandom` output matching ChaCha20 expectations, stable operation without stack spills, and no corruption across repeated block generation.
