# Research: sources/linux/drivers/mfd/khadas-mcu.c

## Purpose
This I2C MFD core supports the Khadas system-control MCU. It creates a cached 8-bit regmap with register access policy and registers user-memory and optional fan-control child devices.

## Important APIs/Data Structures
`khadas_mcu_regmap_config` defines 8-bit registers/values, max register, `REGCACHE_MAPLE`, and custom volatile/writeable callbacks. `khadas_mcu_cells` always creates `khadas-mcu-user-mem`; `khadas_mcu_fan_cells` creates `khadas-mcu-fan-ctrl` when device tree advertises cooling cells.

## Control Flow
Probe allocates `struct khadas_mcu`, stores the device, initializes the I2C regmap, registers the user-memory cell, and conditionally registers the fan-control cell if `#cooling-cells` is present in the OF node.

## Dependencies
It depends on I2C, OF matching, regmap caching, MFD core, and Khadas MCU register definitions.

## Integration Points
It matches `khadas,mcu`. Child drivers share the regmap through parent drvdata and bind to the two MFD cell names.

## Risks
The writeable callback marks manufacturing identity registers read-only while allowing command/status writes; incorrect classification could either block valid commands or permit writes to fixed identity data.

## Test/Build Signals
Runtime signals include successful regmap creation, `khadas-mcu-user-mem` child registration, and optional fan child creation only when the firmware node has `#cooling-cells`.
