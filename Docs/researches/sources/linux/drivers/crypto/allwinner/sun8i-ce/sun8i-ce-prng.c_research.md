# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-prng.c

## Purpose
Provides the Crypto API `stdrng` implementation backed by the sun8i-ce pseudo-random generator. It stores caller-supplied seed material, asks the hardware for enough output to satisfy both the request and a fresh next seed, and rotates the seed after each successful generation.

## Important APIs/Data Structures
- `struct sun8i_ce_rng_tfm_ctx`: seed pointer plus seed length.
- `sun8i_ce_prng_seed()`: allocates or resizes the seed buffer and copies caller material.
- `sun8i_ce_prng_generate()`: builds a PRNG task on reserved flow 3, maps seed and output buffers, and post-processes output into returned bytes plus next seed.

## Control Flow
Init zeroes the RNG context; exit erases and frees the seed. Generate rejects unseeded use, computes a rounded-up transfer size so the hardware emits a whole-number multiple of `PRNG_DATA_SIZE`, DMA-maps the seed as both key and IV, DMA-maps a temporary destination buffer, resumes the device, serializes access with `rnglock`, fills a `struct ce_task` for the variant's PRNG algorithm, submits it on flow 3 through `sun8i_ce_run_task()`, and then copies the first `dlen` bytes to the caller while replacing the stored seed with trailing output bytes.

## Dependencies
Relies on `sun8i-ce.h` definitions, DMA APIs, runtime PM, and the core file's flow/task infrastructure. The algorithm is registered from `sun8i_ce_core.c` under the Crypto RNG API.

## Integration Points
- Uses flow 3, which the core intentionally excludes from general round-robin cipher/hash scheduling.
- Participates in the debugfs statistics maintained by the core algorithm table.
- Shares the same runtime PM policy as the rest of the CE driver, but serializes RNG access independently with `rnglock`.

## Risks
Seed management is entirely stateful inside the TFM; callers that never call `.seed` get `-EINVAL`. The code trusts the hardware output stream enough to recycle part of it as the next seed, so any hardware weakness propagates forward. Temporary output is allocated with `GFP_DMA`, and large requests amplify memory pressure because the implementation asks for extra bytes to preserve seed rotation.

## Test/Build Signals
Compiled only when `CONFIG_CRYPTO_DEV_SUN8I_CE_PRNG` is enabled. Runtime evidence includes the `not seeded` error path, core debugfs byte/request counters, and successful `crypto_register_rng` registration from the core file. The size-rounding logic is an implicit build/test signal because incorrect rounding would show up quickly as DMA-length or output truncation bugs.
