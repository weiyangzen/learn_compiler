# Research: sources/linux/drivers/iio/adc/ti-ads1119.c

## Purpose
This file implements an I2C IIO driver for the TI ADS1119 ADC. It supports firmware-described single-ended and differential channels, configurable gain and sample rate per channel, raw and offset conversions, optional external reference, optional reset GPIO, optional DRDY IRQ/trigger, triggered buffering, debugfs register access, and runtime powerdown.

## Important APIs/Data Structures
- `struct ads1119_state` stores completion, I2C client, reset GPIO, optional trigger, per-channel configuration array, cached config register, and reference voltage.
- `struct ads1119_channel_config` stores gain, data rate, and hardware mux selection for each IIO channel.
- `ads1119_upd_cfg_reg()` writes the config register through the ADS1119 WREG command and caches it.
- `ads1119_single_conversion()` powers up, configures mux/gain/rate, starts conversion, waits by IRQ completion or polling, reads data, sign-extends, and autosuspends.
- `ads1119_alloc_and_config_channels()` parses child nodes into IIO channel specs and hardware mux configs.

## Control Flow
Probe enables `avdd` and `dvdd`, reads optional `vref` or uses the internal 2.048 V reference, gets optional reset GPIO, allocates channels from child nodes, sets up triggered buffering, optionally requests IRQ and registers an owned trigger, resets/initializes the ADC and VREF selection, enables runtime PM, registers powerdown cleanup, and registers IIO.

Direct raw reads and offset reads claim direct mode and call `ads1119_single_conversion()`, using mux-short mode for offset calibration reads. Buffered operation preenables continuous mode and configures the first active channel, resumes runtime PM, starts conversions, then the trigger handler reads data and pushes timestamped scans. If no IRQ-backed own trigger is used, the trigger handler polls DRDY before reading.

## Dependencies
- Uses I2C SMBus commands, completions, GPIO reset, optional IRQ, IIO triggers and triggered buffers, runtime PM, regulator bulk helpers, firmware child-node parsing, and debugfs register access via `iio_info`.

## Integration Points
- Child nodes must use either `single-channel` or `diff-channels`; differential mux support is limited to AIN0-AIN1, AIN1-AIN2, and AIN2-AIN3.
- Optional IRQ serves both direct conversion completion and owned IIO trigger polling depending on buffer state.
- Runtime suspend sends `POWERDOWN`; resume is implicit on the next `START_SYNC`.

## Risks
- `st->num_channels_cfg` can be zero if no child nodes are present; probe allocates only a timestamp channel but most raw operations would be invalid.
- Config writes update the cache after successful I2C writes, but debugfs writes bypass the cache and can desynchronize later operations.
- Buffer preenable sets continuous mode before runtime resume, so communication while suspended depends on the device accepting config writes after prior powerdown.
- `ADS1119_MAX_DRDY_TIMEOUT` is converted with `msecs_to_jiffies()` even though the constant is documented in microseconds, making IRQ wait timeout much longer than the polling timeout.

## Test/Build Signals
- Test child-node parsing for supported single-ended and differential muxes, external and internal references, reset GPIO path, direct raw and offset reads, gain and sample-rate writes, IRQ completion, polling fallback, owned trigger buffering, runtime PM powerdown, and debugfs register access.
