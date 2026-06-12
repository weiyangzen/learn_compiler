# Research: sources/linux/drivers/crypto/amcc/crypto4xx_trng.c

## Purpose
Adds optional Linux `hwrng` support for a dedicated PPC4xx true RNG block separate from the core packet-engine PRNG path. It discovers the TRNG device node, maps its registers, enables the engine through the crypto block control register, and registers a `struct hwrng`.

## Important APIs/Data Structures
- `ppc4xx_trng_data_present()`: polls the TRNG busy bit and reports whether data can be read.
- `ppc4xx_trng_data_read()`: reads one 32-bit word from the TRNG data register.
- `ppc4xx_trng_enable()`: toggles `PPC4XX_TRNG_EN` in the crypto engine's device-control register.
- `ppc4xx_trng_probe()` / `ppc4xx_trng_remove()`: optional lifecycle hooks called by the main core driver.

## Control Flow
Probe finds a compatible TRNG OF node, maps it, allocates a `struct hwrng`, fills its callbacks and private pointer, enables TRNG generation in the main crypto block, writes the DALM control bit, and registers the hwrng with device-managed lifetime. Read-side users first call `data_present`, which polls up to 20 times with small delays, then `data_read` returns one word. Remove unregisters the hwrng, disables TRNG in the main device, unmaps the TRNG registers, and frees the allocated object.

## Dependencies
Depends on OF discovery/mapping, the `hw_random` framework, the crypto-core device structures from `crypto4xx_core.h`, and the device-control constants from `crypto4xx_reg_def.h`.

## Integration Points
- Invoked by `crypto4xx_core.c` after main crypto algorithm registration.
- Uses both `dev->trng_base` and `dev->ce_base`, so it bridges the separate TRNG register block and the main crypto-control block.

## Risks
TRNG discovery is global via `of_find_matching_node(NULL, ...)`, so systems with unusual DT topologies could expose surprising selection behavior. The file mixes device-managed hwrng registration with manual allocation/free for the `struct hwrng`, which is correct here but worth preserving carefully. Polling limits are short, so slow or marginal hardware could present intermittent `data_present` behavior.

## Test/Build Signals
Compiled only when `CONFIG_HW_RANDOM_PPC4XX` is enabled. Successful probe requires both a compatible OF node and a successful `devm_hwrng_register()`. Runtime validation should confirm that `data_present` eventually succeeds under wait mode and that the main crypto device-control register reflects TRNG enablement.
