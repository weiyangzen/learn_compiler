# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-trng.c

## Purpose
This optional feature registers the Turris Omnia MCU true random number generator with the Linux hwrng framework.

## Important APIs/Data Structures
`mcu->trng` is the `struct hwrng` instance. `mcu->trng_entropy_ready` is a completion signaled by the TRNG interrupt handler. `omnia_trng_read` is the hwrng `.read` callback and reads up to 64 bytes of entropy from `OMNIA_CMD_TRNG_COLLECT_ENTROPY`.

## Control Flow
Registration returns when `OMNIA_FEAT_TRNG` is absent. Otherwise it performs an initial one-byte entropy collection to clear any stale interrupt state, initializes the completion, requests the `OMNIA_INT_TRNG` nested IRQ through the GPIO helper, fills the hwrng name/read callback, and registers with `devm_hwrng_register`.

Reads return 0 immediately for nonblocking calls when no completion is pending. Blocking reads wait interruptibly for entropy readiness, collect entropy, derive the byte count from the first reply byte bounded by caller max and 64 bytes, and retry if a blocking read received zero bytes.

## Dependencies
The file depends on the MCU GPIO IRQ helper, hwrng framework, completions, I2C command helpers, and MCU feature bits.

## Integration Points
The base MCU probe calls `omnia_mcu_register_trng` after GPIO registration. The Linux random subsystem consumes the hwrng once registered.

## Risks
The completion is not reinitialized after each read in this file, so behavior depends on completion semantics and interrupt frequency. If a stale interrupt is cleared by another path without entropy collection, registration tries to recover by collecting and discarding a byte. The reply length byte is trusted but clamped.

## Test/Build Signals
Build with `CONFIG_TURRIS_OMNIA_MCU_TRNG`. Test feature absence, initial collect failure, IRQ request failure, hwrng registration, nonblocking read with no entropy, blocking read interrupted by signal, zero-byte retry, and entropy length clamping.
