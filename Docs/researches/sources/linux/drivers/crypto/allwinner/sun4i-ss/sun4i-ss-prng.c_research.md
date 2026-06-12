# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-prng.c

## Purpose
Implements optional pseudo-random number generation for the sun4i Security System.

## Important APIs/Data Structures
- `sun4i_ss_prng_seed()`: copies user-supplied seed material into `ss->seed`
- `sun4i_ss_prng_generate()`: runs the hardware PRNG and emits output
- Uses `SS_SEED_LEN`, `SS_DATA_LEN`, and PRNG control bits from `sun4i-ss.h`

## Control Flow
The seed callback resolves the algorithm template and stores the new seed in the device context. Generation resumes runtime PM, optionally updates debug stats, locks the device, enables PRNG mode, repeatedly writes the current seed words into key registers, reads a chunk of random data from the TX FIFO, then reads back updated seed words from the hardware for the next round. It finally disables the engine, unlocks, and drops the PM reference.

## Dependencies
Depends on the common sun4i SS context, runtime PM, spin locking, and the crypto RNG API.

## Integration Points
Only compiled into the aggregate driver when `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG` is enabled, and registered through the RNG template in `sun4i-ss-core.c`.

## Risks
This is a PRNG, not a TRNG; quality depends on the hardware design and seed handling outside this file. The function truncates `dlen` to a multiple of four bytes, so callers implicitly rely on RNG API expectations about output length granularity.

## Test/Build Signals
Build gated by `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG`. Debug builds contribute request/byte counters to the shared debugfs stats. Validation should cover reseeding, multi-chunk generation, and non-word-aligned requested lengths.
