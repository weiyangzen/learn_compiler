# Research: sources/linux/drivers/crypto/hisilicon/trng/trng.c

## Purpose
This file implements the HiSilicon TRNG v2 platform driver and exposes two interfaces over the same hardware: a `hwrng` provider for generic kernel entropy reads and, on newer hardware revisions, a `crypto_rng` implementation backed by a software DRBG seeded from the hardware random source.

## Important APIs/Data Structures
- `hisi_trng_read()` is the raw hardware-read path used by the `hwrng` registration.
- `hisi_trng_set_seed()`, `hisi_trng_reseed()`, `hisi_trng_get_bytes()`, and `hisi_trng_generate()` implement the DRBG-backed `crypto_rng` flow.
- `struct hisi_trng` stores MMIO base, version, usage counters, bytes generated since last seed, list membership, and a mutex protecting register access.
- `struct hisi_trng_ctx` is the per-crypto-transform context; it points to the selected shared TRNG device.
- `hisi_trng_alg` registers the `stdrng` crypto RNG algorithm with seed and generate callbacks.
- `trng_devices` plus `trng_active_devs` coordinate shared device selection and one-time crypto RNG registration across multiple platform instances.

## Control Flow
- Probe allocates `struct hisi_trng`, maps registers, reads the hardware version, initializes the global device list on first use, adds the device to the list, optionally registers the `crypto_rng` algorithm for non-v1 hardware, and always registers the `hwrng` interface.
- `hisi_trng_init()` chooses the least-used device from the global list for a new crypto RNG transform and increments its `ctx_num`; `hisi_trng_exit()` decrements that count.
- `hisi_trng_seed()` validates seed length and writes 48 bytes of seed material into the DRBG seed registers via `hisi_trng_set_seed()`.
- `hisi_trng_generate()` splits large requests into chunks up to `SW_MAX_RANDOM_BYTES`, locks the device, and calls `hisi_trng_get_bytes()`.
- `hisi_trng_get_bytes()` reseeds when necessary, polls for DRBG output readiness, reads four data registers per block, copies up to 16 bytes to the destination, updates the generated-byte counter, and retriggers generation until the request is satisfied.
- Remove waits until the device can be deleted from the shared list without active contexts, then unregisters the shared crypto RNG implementation when the last active device goes away.

## Dependencies
- Linux crypto RNG registration APIs from `crypto/internal/rng.h`.
- Linux `hwrng` framework for the raw entropy device.
- Platform driver, ACPI matching, MMIO, polling, and random utility APIs.
- Internal dependency between the raw TRNG path and the DRBG path: reseeding the DRBG uses `hisi_trng_read()` to harvest fresh seed material.

## Integration Points
- Upward integration is dual: `devm_hwrng_register()` exposes `/dev/hwrng` style access, while `crypto_register_rng()` exposes the `stdrng` crypto algorithm.
- The crypto path shares physical devices across many transform contexts by choosing from the global linked list rather than allocating one transform per device.
- ACPI ID `HISI02B3` is the discovery contract for platform instantiation.

## Risks
- `hisi_trng_init()` assumes the global list is non-empty and dereferences `ctx->trng` after list iteration; if the crypto algorithm were reachable before any device was probed, that would be unsafe.
- Device removal busy-waits in a loop until `ctx_num` reaches zero, so misbalanced init/exit calls could stall removal indefinitely.
- The DRBG path has hardware-version gating only at registration time; future version differences in the seed/data registers would need additional runtime checks.
- Entropy quality depends on timely reseeding through `random_bytes`; changing the threshold logic could degrade DRBG behavior.

## Test/Build Signals
- Build signals include registration of the platform driver `hisi-trng-v2` and successful linkage of both hwrng and crypto RNG code paths.
- Runtime success signals include successful ACPI probe, `hwrng` registration, and, on non-v1 hardware, successful `stdrng` registration with `trng_active_devs` transitioning from zero to one.
- Failure signals include timeouts while initializing the DRBG or reading data, seed length mismatch logs, and failed device-list removal because contexts are still active.

