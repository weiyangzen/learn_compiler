# Research: sources/linux/drivers/power/reset/tdx-ec-poweroff.c

## Purpose
Implements Toradex SMARC Embedded Controller poweroff and restart over I2C/regmap.

## Important APIs/Data Structures
Important data includes regmap access tables/configuration and functions `tdx_ec_cmd`, `tdx_ec_power_off`, `tdx_ec_restart`, `tdx_ec_register_power_off_restart`, and `tdx_ec_probe`. The driver is an I2C driver matched by OF.

## Control Flow
Probe creates an I2C regmap for the EC and registers managed restart and poweroff sys-off handlers. Each handler sends an EC command byte through `tdx_ec_cmd` and waits for the controller to act.

## Dependencies
Depends on I2C, `REGMAP_I2C`, OF matching, delay helpers, and sys-off APIs.

## Integration Points
Selected by `POWER_RESET_TORADEX_EC`; it integrates Toradex board-controller firmware with Linux shutdown and reboot.

## Risks
I2C communication late in shutdown may fail if the bus/controller is unavailable. Regmap access tables must match EC protocol. EC command failures leave the system running.

## Test/Build Signals
Build with I2C and REGMAP_I2C. Runtime tests should probe the OF compatible, issue poweroff and restart commands, and inject I2C/regmap errors.
