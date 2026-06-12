# Research: sources/linux/drivers/iio/pressure/mprls0025pa.c

## Purpose
This is the shared core for Honeywell MicroPressure MPRLS0025PA-family pressure sensors. It implements IIO pressure channels, transfer-function scaling, pressure range configuration, reset and regulator handling, optional end-of-conversion IRQs, and triggered buffering.

## Important APIs/Data Structures
`struct mpr_func_spec` maps Honeywell transfer functions A/B/C to raw output min/max counts. `enum mpr_variants`, `mpr_triplet_variants`, and `mpr_range_config` translate pressure triplet strings into Pascal ranges. `struct mpr_data` is defined in the header and stores bus ops, buffers, pressure scale/offset, IRQ completion, and reset GPIO.

## Control Flow
Transport probe calls `mpr_common_probe()`. The core allocates IIO state, enables `vdd`, reads `honeywell,transfer-function`, resolves pressure limits either from `honeywell,pressure-triplet` or explicit min/max properties, computes IIO scale and offset, requests an optional EOC IRQ and reset GPIO, resets the chip, sets up triggered buffering, and registers the IIO device. Reads send `MPR_CMD_SYNC`, wait for IRQ completion or a fixed delay, read a NOP response, validate the status byte, and extract a 24-bit pressure count.

## Dependencies
The core depends on transport `struct mpr_ops`, GPIO descriptors, regulators, completions, IRQs, property APIs, IIO buffer helpers, unaligned big-endian helpers, and fixed-point division helpers.

## Integration Points
I2C and SPI wrappers supply the concrete read/write operations. Firmware or device tree properties provide transfer function and range. The optional IRQ converts an EOC signal into a completion used by both direct reads and buffered trigger handling.

## Risks
Invalid status bytes are treated as `-EIO` and busy status as `-EBUSY`, so timing and IRQ wiring directly affect read reliability. Scale/offset math assumes valid positive pressure range and output range. If asynchronous reset or power sequencing is wrong, the first reads may fail status validation.

## Test/Build Signals
Build signals include successful namespace export `IIO_HONEYWELL_MPRLS0025PA` and wrapper linkage. Runtime tests should cover property parsing modes, all transfer functions, IRQ and polling conversions, reset GPIO presence/absence, raw/scale/offset sysfs reads, and triggered buffer samples.

