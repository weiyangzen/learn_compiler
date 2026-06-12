# Research: sources/linux/drivers/gpio/gpio-qixis-fpga.c

## Purpose
This driver exposes selected Layerscape QIXIS FPGA/CPLD registers as 8-bit GPIO chips using gpio-regmap. It supports board-specific fixed output-line masks.

## Important APIs/Data Structures
`struct qixis_cpld_gpio_config` contains an `output_lines` bitmask. Match data provides configurations for `lx2160ardb_sfp` and `ls1046aqds_stat_pres2`. A simple 8-bit regmap config is used when the parent does not already supply a regmap.

## Control Flow
Probe requires a parent device, reads the `reg` property as the base register offset, obtains the parent regmap or maps its own MMIO resource and creates one, builds a gpio-regmap configuration with data/set base pointing to the register, applies fixed output directions, and registers the gpio-regmap chip.

## Dependencies
The driver depends on platform/OF matching, regmap, gpio-regmap, and optionally a parent regmap supplied by the QIXIS parent device.

## Integration Points
It matches `fsl,lx2160ardb-fpga-gpio-sfp` and `fsl,ls1046aqds-fpga-gpio-stat-pres2`. When no parent regmap exists, it treats the device resource as a standalone 8-bit register and resets base to zero.

## Risks
The source assumes exactly 8 GPIOs per instance. Direction capability is fixed by match data, so adding boards requires accurate `output_lines`. If the parent regmap exists, the `reg` property is interpreted as an offset inside that regmap; if not, it is ignored after local mapping.

## Test/Build Signals
Build requires `CONFIG_GPIO_REGMAP` and regmap support. Runtime checks should verify both parent-regmap and local-MMIO paths, fixed direction masks, and correct board-specific line behavior.
