# Research: sources/linux/drivers/power/supply/sbs-battery.c

## Purpose
`sbs-battery.c` is an I2C/SMBus gas-gauge driver for Smart Battery System compliant batteries, including TI bq20z65/bq20z75 variants. It reads SBS word and string commands, handles battery presence, PEC negotiation, capacity mode switching, optional GPIO detect/SMBus alert, and exposes a broad battery power_supply interface.

## Important APIs and Data Structures
- `sbs_data[]` maps internal register indices to power_supply properties, SBS command addresses, and valid ranges.
- `struct sbs_info` stores client, power supply, presence/detect GPIO, retry counts, delayed work, mode lock, TI flags, cached technology, and cached strings.
- SMBus helpers include `sbs_read_word_data()`, `sbs_write_word_data()`, `sbs_read_string_data()`, and fallback block-read logic.
- Property helpers cover status correction, chemistry parsing, manufacture date decoding, unit conversion, capacity mode switching, and TI manufacturer-access health.
- Module parameter `force_load` allows binding even when no battery is detected.

## Control Flow
- `sbs_probe()` clones a descriptor, allocates state, reads retry/platform properties, obtains optional battery-detect GPIO, validates presence unless forced or GPIO-backed, initializes delayed work, registers the battery supply, and requests a GPIO IRQ when available.
- `sbs_get_property()` handles GPIO presence first, dispatches string/numeric/manufacture/capacity properties, updates presence after I2C errors, and converts SBS units to power_supply units.
- Capacity reads temporarily switch `BATTERY_MODE_CAPACITY_MASK` between amps and watts under `mode_lock`, read the requested capacity register, then restore the original mode.
- External power changes schedule polling for a limited retry window to catch state transitions; alerts and GPIO IRQs call `sbs_supply_changed()`.
- Suspend cancels polling and can put TI gauges to sleep through ManufacturerAccess.

## Dependencies
- I2C SMBus word/block APIs, power_supply, GPIO consumer API, delayed work, mutexes, device properties/OF, and optional PM sleep.
- Compatible strings include `sbs,sbs-battery`, `ti,bq20z65`, and `ti,bq20z75`.

## Integration Points
- Registers a battery power supply named `sbs-<dev>`.
- Integrates with chargers through `external_power_changed`.
- Optional `sbs,battery-detect` GPIO supplies hotplug detection; SMBus alert supports manager-forwarded alerts.
- `sbs,disable-charger-broadcasts`, retry-count properties, platform data, and `force_load` tune behavior.

## Risks
- `sbs_serial` is a static global string buffer shared across devices.
- Fallback string reads disable PEC temporarily, reducing integrity protection on adapters without block-read support.
- Capacity mode changes modify battery state; failures while restoring mode can leave the gauge in the requested temporary mode.
- Presence changes depend on either GPIO state or inferred I2C failures, so transient SMBus errors can look like battery removal on systems without a detect GPIO.

## Test/Build Signals
- Build signal is `module_i2c_driver(sbs_battery_driver)` with I2C and OF match tables.
- Runtime validation should cover batteries with and without PEC, GPIO detect present/absent, string-read fallback, TI health mapping, capacity mode restoration, external-power polling, suspend sleep command, and force-load behavior.
