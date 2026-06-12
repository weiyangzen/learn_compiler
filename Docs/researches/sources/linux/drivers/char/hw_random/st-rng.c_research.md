# Research: sources/linux/drivers/char/hw_random/st-rng.c

## Purpose
Implements a small platform hwrng driver for an ST Microelectronics RNG block that fills a 4-sample FIFO of 16-bit values.

## Important APIs/Data Structures
- `struct st_rng_data`: MMIO base and embedded `struct hwrng`.
- `st_rng_read()`: waits for `ST_RNG_STATUS_FIFO_FULL` then drains up to four 16-bit samples from `ST_RNG_DATA_REG`.
- `st_rng_probe()`: allocates state, maps registers, enables the clock, and registers the device.

## Control Flow
- Probe maps the resource, enables the unnamed clock, fills the `hwrng` struct (`name`, `read`, `priv`), and registers it.
- Reads poll the status register up to `ST_RNG_FILL_FIFO_TIMEOUT` microseconds, then read up to `min(max, ST_RNG_FIFO_SIZE)` bytes from the FIFO.
- If the FIFO never fills, the read returns `0` rather than a hard error.

## Dependencies
- Platform bus, DT compatible `st,rng`, clock framework, MMIO helpers, hwrng core.

## Integration Points
- Platform driver name `st-hwrandom`.
- Provides no explicit init/cleanup callbacks; clock lifetime is probe-scoped through devm enablement.

## Risks
- Status bits for bad sequence/alternance exist but are not acted upon.
- Fixed timeout and FIFO-full requirement may reduce availability under slow hardware conditions.
- Returns zero on timeout, which can mask persistent failures as empty reads.

## Test/Build Signals
- Successful probe logs `Successfully registered HW RNG`.
- Failures are primarily mapping, clock, or hwrng registration errors.
