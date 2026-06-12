# Research: sources/linux/include/vdso/getrandom.h

## Purpose
This header defines state and exported prototypes for the vDSO `getrandom()` fast path.

## Important APIs/Data Structures
`vgetrandom_state` holds buffered ChaCha20 output, next key material, generation snapshot, batch position, and an in-use reentrancy guard. Prototypes include `__arch_chacha20_blocks_nostack()` and `__vdso_getrandom()`.

## Control Flow
Userspace passes opaque per-thread state to the vDSO entry. The implementation uses cached random batches while the RNG generation remains current, regenerates with ChaCha20 as needed, and falls back when flags/state/initialization require it.

## Dependencies
It includes `<linux/types.h>` and relies on architecture code to provide stackless ChaCha20 block generation.

## Integration Points
It integrates with `vdso_rng_data` from `datapage.h`, libc getrandom wrappers, and architecture vDSO export tables.

## Risks
Random state must avoid reuse across reseeds and must be signal-safe via `in_use`. Stackless generation is explicitly required to avoid leaking stack data across fork.

## Test/Build Signals
Signals include vDSO export availability, getrandom correctness tests, fallback behavior before RNG readiness, and no duplicate output across generation changes.
