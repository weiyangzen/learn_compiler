# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-core.c

## Purpose
This is the platform-driver and algorithm-registration hub for the Allwinner Crypto Engine driver. It describes SoC variants, allocates per-flow crypto engines and DMA task buffers, manages runtime power and clocks, handles IRQ completion, and exposes the algorithm table that binds skcipher, ahash, and RNG operations to the rest of the sun8i-ce implementation.

## Important APIs/Data Structures
- `struct ce_variant`: per-SoC capability matrix covering cipher/hash IDs, block modes, clock layout, ESR format, PRNG/TRNG algorithm IDs, and descriptor quirks such as byte-count units and word-addressed DMA.
- `struct sun8i_ce_flow`: one crypto-engine lane plus completion state and a DMA-coherent `struct ce_task`.
- `struct sun8i_ce_alg_template ce_algs[]`: static registry of AES/3DES, hash, and PRNG algorithms with Crypto API metadata and per-algorithm stats.
- `sun8i_ce_run_task()`: the low-level submit/wait/error-check path used by hash, cipher, PRNG, and TRNG code.
- `sun8i_ce_probe()` / `sun8i_ce_remove()`: lifetime entry points for platform registration.

## Control Flow
Probe allocates `struct sun8i_ce_dev`, selects the `ce_variant` from DT match data, maps registers, fetches clocks/reset, allocates per-flow engines plus DMA task descriptors, enables runtime PM, installs the IRQ handler, and registers supported algorithms after filtering them through the variant capability table. Each worker path later fills a `struct ce_task` and calls `sun8i_ce_run_task()`, which enables the flow IRQ bit, writes the descriptor address to `CE_TDQ`, starts the task through `CE_TLR`, waits for completion, and decodes `CE_ESR` according to the SoC-specific error layout. Remove unregisters algorithms, optional HWRNG, debugfs state, and flow resources.

## Dependencies
Depends on Linux Crypto API registration helpers (`crypto_engine_register_*`, `crypto_register_rng`), runtime PM, clock/reset frameworks, DMA-coherent allocation, and DT matching. It delegates actual request formatting to helpers declared in `sun8i-ce.h` and implemented in sibling cipher/hash/RNG files.

## Integration Points
- Called by the platform bus via `module_platform_driver`.
- Exposes per-flow `crypto_engine` instances consumed by `sun8i_ce_cipher_do_one()` and `sun8i_ce_hash_run()`.
- Registers optional TRNG support through `sun8i_ce_hwrng_register()` when the config and variant allow it.
- Publishes debug counters through debugfs when `CONFIG_CRYPTO_DEV_SUN8I_CE_DEBUG` is enabled.

## Risks
Error handling is variant-specific; a bad `ce_variant` entry misinterprets ESR bits and can hide hardware faults. Flow 3 is reserved for RNG/TRNG work, so round-robin selection intentionally excludes it. Runtime PM is tied to TFM lifetime rather than individual requests, which is efficient but means init/exit correctness matters. Clock-rate tuning is explicitly hardware-sensitive, especially on H3 where overclocked DMA can pass selftests but fail under real storage workloads.

## Test/Build Signals
Build-time coverage is visible through the static `ce_algs[]` table and the `CONFIG_CRYPTO_DEV_SUN8I_CE_HASH/PRNG/TRNG` guards. Probe logs registration decisions and die ID discovery, which are useful boot-time smoke signals. Debugfs stats expose request and fallback counts for runtime validation, and the comments call out LUKS-style integration testing as a stronger signal than simple selftests.
