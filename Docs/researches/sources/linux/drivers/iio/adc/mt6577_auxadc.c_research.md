# Research: sources/linux/drivers/iio/adc/mt6577_auxadc.c

## Purpose

This file implements the MediaTek SoC AUXADC IIO driver for MT6577-family-compatible blocks. It exposes sixteen voltage channels as processed millivolt readings and handles SoC-specific sampling calibration and global-idle checks.

## Important APIs/Data Structures

- `struct mt6577_auxadc_device` stores MMIO base, main clock, mutex, and compatibility flags.
- `struct mtk_auxadc_compatible` selects `sample_data_cali` and `check_global_idle` behavior.
- `mt6577_auxadc_iio_channels[]` defines channels 0 through 15 with `IIO_CHAN_INFO_PROCESSED`.
- `mt6577_auxadc_read()` performs the register-level sample sequence.
- `mt6577_auxadc_read_raw()` converts raw 12-bit data to millivolts over a 1500 mV full range.
- Suspend/resume callbacks power down/up the ADC block and clock.

## Control Flow

Probe allocates the IIO device, maps MMIO resources, enables the `main` clock, verifies a nonzero clock rate, reads compatible data, powers up the AUXADC block by setting `MT6577_AUXADC_PDN_EN`, registers a managed power-off action, and registers the IIO device. A processed read clears the channel request bit, waits for the old ready bit to clear, sets the channel request bit, delays for sampling, optionally waits for global idle in `CON2`, waits for the channel ready bit, reads the 12-bit data field, optionally passes it through the calibration stub, and scales to millivolts.

## Dependencies

- MMIO access through platform resources.
- `main` clock via the common clock framework.
- IIO direct-mode core.
- Device-tree match data for MediaTek compatibles such as `mediatek,mt8173-auxadc`, `mediatek,mt8186-auxadc`, and `mediatek,mt6765-auxadc`.
- Runtime PM-like suspend/resume through simple dev PM ops.

## Integration Points

The driver is a standalone platform driver for the SoC AUXADC block. Its OF match data maps compatible strings to behavior flags. The IIO values are already processed, not raw plus scale, so consumers see millivolts from `IIO_CHAN_INFO_PROCESSED`. Suspend/resume integrates with system sleep by toggling ADC powerdown and the clock.

## Risks

- `mt_auxadc_get_cali_data()` is a stub returning raw data, even when `sample_data_cali` is true.
- Processed-value conversion assumes a fixed 1500 mV reference and 12-bit precision.
- Timeout paths return `-ETIMEDOUT` after logging but do not clear pending request state beyond the current sequence.
- The channel request uses `1 << chan->channel`; channel count assumptions must stay within register width.

## Test/Build Signals

Build with platform, clock, MMIO, IIO, and OF support. Runtime validation should read all sixteen processed channel files, exercise compatibles with and without global-idle polling, verify suspend/resume disables and restores the clock/power bit, and force ready-bit timeouts to confirm error returns and logging.
