# Research: sources/linux/drivers/iio/adc/ti-ads1015.c

## Purpose
This file implements an I2C IIO driver for TI ADS1015, ADS1115, and TLA2024 ADCs. It supports single-ended and differential voltage channels, per-channel PGA scale and data rate, runtime PM, one-channel triggered buffering, and comparator threshold events for chips that have comparator registers.

## Important APIs/Data Structures
- `struct ads1015_chip_data` selects channel table, IIO info operations, data-rate table, scale table, and comparator availability.
- `struct ads1015_data` stores regmap, operation mutex, per-channel PGA/data-rate config, comparator event state, threshold data, chip data, and a `conv_invalid` stale-conversion flag.
- `ads1015_get_adc_result()` updates mux/PGA/data-rate/comparator config, waits for old/new conversion periods when needed, and reads the conversion register.
- Event operations read/write threshold values, comparator queue period, and enable/disable one active comparator event channel.
- Buffer setup uses one-hot scan validation and prevents comparator events and buffering from being active together.

## Control Flow
Probe gets chip match data, allocates state, initializes threshold defaults, reads optional child-node channel configs (`ti,gain`, `ti,datarate`) or falls back to defaults, initializes a regmap with writable ranges appropriate to the chip, sets up a triggered buffer, optionally configures and requests comparator IRQ, switches to continuous mode, enables runtime PM autosuspend, and registers IIO.

Direct raw reads lock, claim direct mode, resume runtime PM, update configuration, wait out stale conversion timing if needed, read and sign-extend the sample, then autosuspend. Triggered buffer reads keep power on between preenable/postdisable, read the first active channel, and push a timestamped sample.

Comparator event enable writes threshold registers, powers the device, marks the active event channel and mode, and primes a conversion. The threaded IRQ clears the latched ALERT/RDY state by reading conversion data and pushes an IIO threshold event.

## Dependencies
- Uses I2C regmap, runtime PM, mutex cleanup guards, IIO events, IIO triggered buffers, IRQ trigger-type inspection, and firmware child-node properties.

## Integration Points
- ADS1015/ADS1115 expose comparator events when an IRQ is present; TLA2024 uses a restricted regmap and no event operations.
- The child-channel configuration is kept compatible with an older hwmon ABI by using raw PGA and data-rate indexes.
- Removal unregisters IIO, disables runtime PM, marks the device suspended, and writes single-shot mode to power down.

## Risks
- Only one comparator event channel can be active; raw reads of other channels return `-EBUSY` while an event is enabled.
- Continuous-mode conversions require `conv_invalid` timing delays after mux/rate changes; incorrect data-rate tables or PM state can return stale data.
- Event and buffer mutual exclusion relies on direct-mode claims and state checks.
- Runtime PM is enabled after putting the chip in continuous mode; probe error after PM enable relies on devm/unregister ordering not present for every path.

## Test/Build Signals
- Test raw/scale/sample-frequency reads and writes on ADS1015 and ADS1115, TLA2024 no-comparator behavior, child-node defaults, one-hot triggered buffers, comparator thresholds/events, IRQ polarity handling, and runtime suspend/resume stale-conversion handling.
