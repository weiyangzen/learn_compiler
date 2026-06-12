# Research: sources/linux/drivers/iio/pressure/abp060mg.c

## Purpose
This file implements a direct-mode I2C IIO driver for Honeywell ABP pressure sensors. It exposes pressure raw counts along with scale and offset values derived from the selected sensor variant.

## Important APIs/Data Structures
- `enum abp_variant` enumerates gage and differential variants in kPa/mbar and psi nomenclatures.
- `struct abp_config` maps each variant to pressure minimum and maximum in pascals.
- `struct abp_state` stores the I2C client, mutex, bus-dependent measure-request length, scale, and offset.
- `abp060mg_channels` exposes one `IIO_PRESSURE` channel with raw, offset, and scale.

## Control Flow
Probe allocates an IIO device, records the variant from the I2C ID table, chooses a zero- or one-byte measurement request depending on SMBus quick support, computes scale/offset, initializes the mutex, and registers the IIO device. A raw read sends a measurement request, sleeps 40 ms, receives two big-endian words, rejects error/status bits and out-of-range counts, then returns pressure counts.

## Dependencies
- I2C master send/receive and optional SMBus quick functionality.
- IIO direct mode and mutex serialization.
- Variant selection depends on the I2C device ID `driver_data`.

## Integration Points
- Registered as I2C driver `abp060mg`.
- Supports many I2C ID aliases for equivalent mbar/kPa and psi variants.
- Enabled by `CONFIG_ABP060MG` and built as `abp060mg.o`.

## Risks
- There is no OF match table, so firmware enumeration depends on I2C ID matching.
- Pressure scaling is entirely variant-table driven; wrong ID selection yields plausible but incorrect engineering units.
- `msleep_interruptible()` return is ignored, so interrupted sleep does not abort conversion waiting.
- Counts outside the calibrated 10%-90% window are returned as `-EIO`, which callers must tolerate.

## Test/Build Signals
- Build requires `CONFIG_ABP060MG` and `I2C`.
- Runtime validation should check raw count range, scale/offset ABI output, and both SMBus-quick and dummy-byte adapters.
- Probe coverage should include at least one gage and one differential variant to validate offset differences.
