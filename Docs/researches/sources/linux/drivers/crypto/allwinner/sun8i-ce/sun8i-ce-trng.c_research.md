# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-trng.c

## Purpose
Implements optional hardware RNG registration for the sun8i-ce true random generator path. It exposes a Linux `hwrng` device instead of a Crypto API RNG TFM and is wired only for SoC variants that advertise a TRNG algorithm ID.

## Important APIs/Data Structures
- `sun8i_ce_trng_read()`: the `hwrng.read` callback that performs one hardware transfer and returns the number of bytes filled.
- `sun8i_ce_hwrng_register()` / `sun8i_ce_hwrng_unregister()`: conditionally bind and unbind the `struct hwrng` embedded in `struct sun8i_ce_dev`.

## Control Flow
Registration checks the variant's `trng` capability and fills `ce->trng` only when present. A read request rounds the requested size up to a 32-byte multiple, allocates a DMA buffer, resumes the device, locks `rnglock`, programs a minimal `struct ce_task` with the TRNG algorithm ID and output descriptor on flow 3, submits the task through `sun8i_ce_run_task()`, and copies the first `max` bytes to the caller on success.

## Dependencies
Depends on the CE descriptor/task infrastructure from `sun8i-ce.h`, runtime PM and DMA mapping, and the kernel `hw_random` framework. The feature is compiled only when TRNG support is enabled in Kconfig and registration is invoked from the core probe/remove paths.

## Integration Points
- Shares flow 3 and `rnglock` with the PRNG implementation.
- Hooks into probe/remove in `sun8i_ce_core.c`.
- Feeds debug stats stored directly in `struct sun8i_ce_dev` when both TRNG and debug support are enabled.

## Risks
The file itself warns that the older TRNG variant is not reliable under `rngtest`, so variant selection is critical. Reads are synchronous and allocate temporary DMA memory for each call, which is simple but adds latency and allocation pressure. Because the returned length is the caller's `max` while the DMA length is rounded up, debugging must distinguish transport size from visible output size.

## Test/Build Signals
Build-time gating comes from `CONFIG_CRYPTO_DEV_SUN8I_CE_TRNG`. Successful `hwrng_register()` plus absence of the `TRNG not supported` probe log is the main integration signal. Runtime debug builds expose request and byte counters, and hardware quality concerns are explicitly tied to external validation with `rngtest`.
