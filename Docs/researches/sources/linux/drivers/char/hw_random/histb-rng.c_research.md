# Research: sources/linux/drivers/char/hw_random/histb-rng.c

## Purpose
Provides a HiSilicon STB RNG backend with configurable post-processing depth exposed through sysfs.

## Important APIs/data structures
- `struct histb_rng_priv { rng, base }`.
- Configuration helpers `histb_rng_init()`, `histb_rng_get_depth()`.
- Read path `histb_rng_read()` and wait helper `histb_rng_wait()`.
- Sysfs attribute `depth` via `DEVICE_ATTR_RW(depth)`.

## Control flow
- Probe maps MMIO, initializes the block with default depth 144, waits for the device to become usable, then registers the hwrng and attaches the sysfs group.
- `histb_rng_init()` selects source 2, enables post-processing and drop mode, and programs the depth field.
- `read()` loops over 32-bit words, waiting for `DATA_COUNT` if necessary, and errors only if the wait times out before any word is produced.
- Sysfs writes call `histb_rng_init()` again to reconfigure the depth live.

## Dependencies
- Platform MMIO, polling helpers, sysfs device groups, and the hwrng core.

## Integration points
- Sysfs `depth` is a tuning surface directly on the platform device.
- OF compatible `hisilicon,histb-rng` controls instantiation.

## Risks
- Read loop iterates by `sizeof(u32)` but trusts the caller buffer alignment/casting.
- Depth changes happen live with no explicit synchronization against concurrent reads.
- Timeout behavior can yield short reads under load or slow entropy generation.

## Test/build signals
- Build signal: driver publishes a sysfs group in its `platform_driver`.
- Runtime failures include bring-up timeout and per-read generation timeout logs.
- Validation is successful probe plus depth read/write behavior and sustained hwrng output.
