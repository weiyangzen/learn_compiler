# Research: sources/linux/drivers/iio/adc/ti-ads1100.c

## Purpose
This file implements an I2C IIO driver for ADS1100 and ADS1000 single-channel ADCs. It exposes signed raw voltage, selectable PGA scale, selectable data rate when supported, available-value lists, regulator-backed reference scaling, and runtime PM that powers down the analog path.

## Important APIs/Data Structures
- `struct ads1100_data` stores I2C client, `vdd` regulator, mutex, precomputed available scales, cached config byte, and whether the chip supports data-rate selection.
- `ads1100_set_config_bits()` writes the single-byte config register and updates the cache.
- `ads1100_get_adc_result()` resumes runtime PM, reads the 16-bit conversion result, autosuspends, shifts according to data-rate resolution, and sign-extends.
- `ads1100_set_scale()` maps an IIO scale request to a PGA bit setting using current `vdd`.
- Runtime suspend writes single-shot mode and disables `vdd`; runtime resume re-enables `vdd` and continuous mode.

## Control Flow
Probe allocates state, enables the `vdd` regulator, sets the ADC to continuous 8 sps mode, reads back data/config bytes, detects whether data-rate bits are writable, registers cleanup to disable continuous mode, computes scale availability, enables runtime PM autosuspend, and registers IIO.

Raw reads lock the device, claim direct mode, read a sample through runtime PM, and return it. Scale and sample-frequency reads use the cached config. Writes update config bits through the same mutex-protected helper.

## Dependencies
- Uses I2C master send/receive, regulator consumer API, runtime PM, mutex cleanup guards, units macros, and IIO direct mode/available-list ABI.

## Integration Points
- IDs and OF compatibles cover `ads1100` and `ads1000`; the detected `supports_data_rate` flag limits available rates for ADS1000-like devices.
- Supply name is `vdd`, which also acts as full-scale reference.

## Risks
- `ads1100_set_scale()` calls `regulator_get_voltage()` without checking for a negative error before using it in arithmetic.
- Runtime suspend disables the regulator, so cached config assumes the next resume write restores relevant state.
- Probe's capability detection depends on writing 8 sps continuous mode and reading config back from the third byte.

## Test/Build Signals
- Test ADS1100 data-rate writes, ADS1000 limited-rate behavior, scale writes for all PGA gains, runtime suspend/resume around raw reads, regulator disable cleanup, and signed conversion alignment at every data rate.
