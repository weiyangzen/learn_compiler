# Research: sources/linux/drivers/power/supply/sbs-manager.c

## Purpose
`sbs-manager.c` drives SBS Smart Battery System Managers, including LTC1760. The manager sits at I2C address `0x0a`, multiplexes access to up to four smart batteries at `0x0b`, exposes manager online/charge-type properties, optionally registers GPIO inputs for battery presence, and forwards SMBus alerts to child battery devices.

## Important APIs and Data Structures
- `struct sbsm_data` holds the manager client, I2C mux core, power supply, selected channel, GPIO chip, LTC1760 flag, supported battery bitmap, and cached alert state.
- `sbsm_read_word()` and `sbsm_write_word()` provide retrying SMBus word access.
- `sbsm_select()` implements I2C mux channel selection by writing the battery-select bit to `BATSYSSTATE`.
- `sbsm_get_property()`, `sbsm_set_property()`, and `sbsm_prop_is_writeable()` expose AC online and LTC1760 turbo charge type.
- `sbsm_alert()` decodes manager state changes and forwards alerts to battery children under mux adapters.

## Control Flow
- `sbsm_probe()` validates address `0x0a` and SMBus word support, allocates state, determines LTC1760 mode from I2C ID, reads supported battery bitmap, creates an I2C mux, adds adapters for supported battery slots, sets up optional GPIOs, and registers the mains power supply.
- Property reads directly query manager registers; LTC1760 charge type additionally reads the LTC command register for turbo mode.
- Alerts compare current and previous state registers, notify the manager power supply on AC changes, and invoke child battery drivers' `.alert()` callbacks for affected battery channels.

## Dependencies
- I2C, I2C mux, GPIO provider API, power_supply, device properties, OF matching, and SMBus alert infrastructure.
- Compatible strings are `sbs,sbs-manager` and `lltc,ltc1760`; I2C IDs are `sbs-manager` and `ltc1760`.

## Integration Points
- Creates muxed I2C adapters that allow normal SBS battery drivers to bind to per-slot virtual buses.
- Registers a mains power supply named `sbsm-<dev>`.
- Optional `gpio-controller` property exposes battery-state bits through a GPIO chip.
- LTC1760 exposes writable `POWER_SUPPLY_PROP_CHARGE_TYPE` to control turbo mode.

## Risks
- The driver assumes the manager listens only at `0x0a`; misdescribed hardware fails probe.
- Alert forwarding depends on child devices living at address `0x0b` and having an alert callback.
- Channel numbers are written as one-based battery selectors; off-by-one changes would select wrong packs.
- GPIO values mirror raw `BATSYSSTATE` bits and may not map to intuitive polarity without board knowledge.

## Test/Build Signals
- Build signal is `module_i2c_driver(sbsm_driver)`.
- Runtime validation should cover manager-only and LTC1760 IDs, supported battery bitmaps, mux adapter creation, channel selection, GPIO controller registration, charge-type writes, and alert forwarding to child SBS batteries.
