# Research: sources/linux/drivers/crypto/loongson/loongson-rng.c

## Purpose
This file implements a crypto RNG driver backed by the Loongson security engine. It registers a `stdrng` provider with the kernel crypto API, distributes users across available engine instances, and issues engine commands to seed or generate random bytes.

## Important APIs / Data Structures
- `struct loongson_rng_list` tracks discovered RNG devices and whether the crypto algorithm has been globally registered.
- `struct loongson_rng` binds one SE engine instance, a usage counter, and a mutex.
- `loongson_rng_generate()` and `loongson_rng_seed()` translate crypto RNG requests into SE engine commands.
- `loongson_rng_init()` / `loongson_rng_exit()` assign the least-used device to each transform instance.
- `struct rng_alg loongson_rng_alg` advertises `"stdrng"` / `"loongson_stdrng"` to the crypto API.

## Control Flow
Probe allocates a per-device RNG object, initializes an SE engine in RNG mode, primes the command block, and registers the crypto algorithm the first time any device appears. Transform initialization picks the least-used device from the global list and increments its usage count. `generate()` locks the chosen device, repeatedly asks the engine for chunks up to the engine buffer size, checks the returned status block, and copies bytes into the caller buffer. `seed()` similarly copies seed material into the engine data buffer, sends the command, and checks the returned status.

## Dependencies
- Loongson SE engine APIs from `<linux/mfd/loongson-se.h>`.
- Kernel crypto RNG core via `<crypto/internal/rng.h>`.
- Platform-driver infrastructure.

## Integration Points
- Requires a parent MFD Loongson SE device exposing the RNG engine.
- Registers with the generic kernel crypto API rather than with `hwrng`.

## Risks
- There is probe-only add logic but no remove path in this file, so lifecycle assumptions depend on platform-driver/module behavior and devm cleanup.
- `loongson_rng_init()` assumes at least one device exists in the global list; that is safe only because transforms are not useful before probe registration.
- Command-return checking is minimal and maps nonzero engine status to `-EIO`.

## Test / Build Signals
- Built when `CRYPTO_DEV_LOONGSON_RNG` is enabled.
- Good signals include successful `crypto_register_rng()`, correct chunked generation beyond one engine buffer, and rejection of too-short seeds.
- Multi-device testing is relevant because the file load-balances transform attachment by `used` count.
