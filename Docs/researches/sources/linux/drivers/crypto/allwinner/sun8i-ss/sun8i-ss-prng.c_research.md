# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-prng.c

## Purpose
Implements the SecuritySystem pseudo-random generator as a Crypto API RNG. It accepts an external seed, requests extra hardware output so the seed can be rotated, and serializes access through the device-wide mutex because the RNG path bypasses `crypto_engine`.

## Important APIs/Data Structures
- `struct sun8i_ss_rng_tfm_ctx`: current seed and length.
- `sun8i_ss_prng_seed()`: stores seed material, reallocating if the length changes.
- `sun8i_ss_prng_generate()`: computes the transfer size, configures PRNG registers directly, waits for completion on a selected flow, and updates the stored seed from returned bytes.

## Control Flow
Init zeroes the context and exit securely frees the seed. Generate rejects unseeded use, computes a transfer size large enough for output plus a replacement seed and aligned to `PRNG_DATA_SIZE`, chooses a flow, DMA-maps the seed and destination buffer, resumes the device, locks `mlock`, writes IV/key/destination/length registers, starts the PRNG, and waits for the flow completion interrupt. On success it copies the requested bytes to the caller and rotates the seed from trailing output data.

## Dependencies
Relies on `sun8i-ss.h`, DMA mapping, runtime PM, and the IRQ/completion infrastructure created in `sun8i-ss-core.c`. The algorithm is linked only when the PRNG object is built by the Makefile.

## Integration Points
- Registered conditionally from the core algorithm table as `sun8i-ss-prng`.
- Shares flow completions with cipher/hash users but bypasses `crypto_engine`, so it holds `mlock` across the whole request to exclude competing work.
- Debug stats contribute to the core debugfs view.

## Risks
Holding `mlock` until completion blocks other flows as well as the chosen flow, which simplifies correctness but can throttle unrelated crypto work. The timeout is derived from the byte count in jiffies, so large requests have different latency behavior than cipher/hash paths. As with the CE PRNG, seed recycling trusts the hardware stream and makes RNG state quality hardware-dependent.

## Test/Build Signals
Compiled only with `CONFIG_CRYPTO_DEV_SUN8I_SS_PRNG`. Runtime signals include the explicit `The PRNG is not seeded` failure, successful `stdrng` registration, and debugfs byte/request counters. Quality validation should include external tools such as `rngtest`, because correct completion alone does not prove good entropy.
