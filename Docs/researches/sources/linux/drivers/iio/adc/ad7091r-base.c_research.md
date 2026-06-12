# Research: sources/linux/drivers/iio/adc/ad7091r-base.c

## Purpose

This file provides the shared IIO core for AD7091R-family ADC frontends. Bus-specific drivers provide regmap initialization, chip metadata, optional setup, and mode-setting callbacks; the base handles raw reads, scale reporting, threshold events, IRQ event dispatch, voltage reference selection, and final IIO registration.

## Important APIs and Data Structures

- `ad7091r_events` defines rising threshold, falling threshold, and hysteresis event specs exported to frontend modules.
- `ad7091r_probe()` is the exported common probe entry used by AD7091R I2C/SPI variants.
- `ad7091r_read_raw()` exposes direct raw conversion and scale attributes.
- `ad7091r_read_event_config()`, `ad7091r_write_event_config()`, `ad7091r_read_event_value()`, and `ad7091r_write_event_value()` implement per-channel threshold event ABI.
- `ad7091r_event_handler()` reads the alert register and pushes IIO threshold events.
- `ad7091r_writeable_reg()` and `ad7091r_volatile_reg()` provide common regmap access policy.

## Control Flow

`ad7091r_probe()` allocates an IIO device, asks the frontend to initialize the regmap, installs common IIO info, runs optional frontend setup, chooses IRQ-capable or non-IRQ chip info, enables ALERT when IRQ is present, requests the threaded IRQ, selects channel metadata, obtains optional external `vref`, enables internal reference if no regulator is supplied, sets command mode by default, and registers the IIO device.

Direct raw reads are allowed only in command mode. The base writes the channel selection register with the requested channel in both low and high bytes, performs a dummy result read to absorb the documented one-conversion latency, reads the result again, verifies the returned channel ID through the chip callback, and returns the 12-bit conversion result.

Event enable state is inferred from high/low threshold registers rather than a separate software flag. Enabling any event sets the alert-enable bit. Disabling rising or falling events writes the corresponding threshold to the non-triggering extreme. IRQ handling reads the alert bitmap and pushes rising/falling events for each channel bit pair.

## Dependencies

The base depends on IIO core/events, regmap, regulator framework, interrupts, mutex cleanup guards, and the declarations in `ad7091r-base.h`. It has no direct bus dependency; I2C/SPI-specific behavior is supplied by the frontend through `struct ad7091r_init_info`.

## Integration Points

- Frontend drivers import namespace `IIO_AD7091R` and call `ad7091r_probe()`.
- Frontends provide `struct ad7091r_chip_info` variants for IRQ and non-IRQ channel tables.
- Regmap volatility/writeability helpers are reused by frontend regmap configs.
- IIO userspace sees raw and scale attributes, and event attributes when the selected channel table includes `ad7091r_events`.

## Risks

The raw read path depends on channel-ID verification after a dummy conversion; frontend `reg_result_chan_id()` callbacks must match the bus variant's result encoding. Disabling event generation by writing threshold extremes can overwrite user threshold values. `ad7091r_write_event_config()` enables the global alert bit but does not restore previous threshold values. Probe selects IRQ chip info only when an IRQ number is provided, so firmware/board IRQ configuration changes the ABI by adding or removing event attributes.

## Test and Build Signals

Build signals include successful symbol export/import with frontend modules. Runtime signals include successful probe through a frontend, command-mode direct reads returning the requested channel ID, scale values sourced from external regulator or internal reference, event attributes appearing only for IRQ-capable registrations, and IRQs pushing rising/falling IIO events based on ALERT register bits.
