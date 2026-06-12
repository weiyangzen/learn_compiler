# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-core.c

## Purpose
Acts as the probe/registration hub for the sun4i Security System driver. It declares the algorithm table, manages clocks/reset/runtime PM, registers crypto algorithms, and exposes optional debugfs statistics.

## Important APIs/Data Structures
- `struct ss_variant` instances `ss_a10_variant` and `ss_a33_variant`
- `ss_algs[]`: array of ahash, skcipher, and optional RNG algorithm templates
- `sun4i_ss_probe()` / `sun4i_ss_remove()`
- Runtime PM helpers `sun4i_ss_pm_init()`, `sun4i_ss_pm_suspend()`, `sun4i_ss_pm_resume()`
- `sun4i_ss_debugfs_show()`: reports per-algorithm request/fallback statistics

## Control Flow
Probe validates DT presence, allocates `sun4i_ss_ctx`, maps MMIO, acquires clocks/reset, configures clock rates, initializes runtime PM, briefly powers the device to read the die ID, then iterates `ss_algs[]` registering skcipher, ahash, and optional RNG algorithms. On success it creates `sun4i-ss/stats` debugfs nodes. Removal unregisters every registered algorithm and disables runtime PM; probe failures unwind both algorithm registration and PM initialization.

## Dependencies
Depends on DT match data, clock/reset frameworks, runtime PM, debugfs, the crypto API, and implementation callbacks from the cipher/hash/PRNG files.

## Integration Points
This file ties together all `sun4i-ss` subcomponents. The algorithm templates point directly at callbacks in `sun4i-ss-cipher.c`, `sun4i-ss-hash.c`, and `sun4i-ss-prng.c`, while `sun4i-ss.h` provides the common context and register layout.

## Risks
Probe is hardware-resource heavy, so failures in clock rates, reset control, or MMIO mapping prevent the whole driver from loading. The algorithm table is global and stores back-pointers to the probed device, so the implementation assumes one active device instance. Runtime PM strategy keeps the block suspended unless a TFM exists, which is efficient but sensitive to mismatched get/put calls.

## Test/Build Signals
Built as a module-capable platform driver with OF matches for `"allwinner,sun4i-a10-crypto"` and `"allwinner,sun8i-a33-crypto"`. Runtime signals include die-ID logs, algorithm registration success, and optional debugfs counters under `/sys/kernel/debug/sun4i-ss/stats`.
