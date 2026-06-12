# Research: sources/linux/drivers/power/supply/s2mu005-battery.c

## Purpose
`s2mu005-battery.c` is an I2C fuel-gauge driver for the Samsung S2MU005 PMIC. It exposes battery voltage, current, capacity, and status through the power_supply subsystem using 16-bit little-endian regmap reads.

## Important APIs and Data Structures
- `struct s2mu005_fg` stores device, regmap, registered power supply, and `monout_mutex`.
- `s2mu005_fg_regmap_config` sets 8-bit register addresses and 16-bit little-endian values.
- Measurement helpers read `RVBAT`, `RCURCC`, `RSOC`, and `MONOUT` after selecting average voltage/current through `MONOUTSEL`.
- `s2mu005_fg_get_property()` maps six battery properties to helper functions.
- `s2mu005_handle_irq()` sleeps briefly and then notifies the power_supply core.

## Control Flow
- `s2mu005_fg_i2c_probe()` allocates state, initializes regmap, initializes the MONOUT mutex, gets the matched descriptor, registers the battery power supply, and requests a threaded IRQ.
- Average current and voltage reads lock `monout_mutex`, write a selector register, then read the shared `MONOUT` register.
- Status calculation compares instantaneous and average currents; negative current means discharging, zero instantaneous current means not charging, and positive current means charging or full when capacity exceeds 98%.

## Dependencies
- I2C, regmap, mutexes, threaded IRQs, power_supply, firmware node matching, and Linux unit macros.
- OF compatible is `samsung,s2mu005-fuel-gauge`.

## Integration Points
- Registers a battery power supply named `s2mu005-fuel-gauge`.
- Uses `power_supply_changed()` on IRQ so user space can refresh readings.
- Device match data provides the descriptor, allowing compatible-specific descriptors if extended later.

## Risks
- The probe path logs mutex initialization errors but does not return the error, so a failed `devm_mutex_init()` can be ignored.
- Current sign convention is inverted with unary negative casts; integrations must confirm charging/discharging polarity matches the PMIC wiring.
- `devm_request_threaded_irq()` is called even when `client->irq` is absent or invalid.

## Test/Build Signals
- Build signal is `module_i2c_driver(s2mu005_fg_i2c_driver)`.
- Runtime checks should verify regmap endian conversion, average MONOUT serialization, IRQ notification, current sign behavior, and capacity/status thresholds.
