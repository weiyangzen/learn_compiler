# Research: sources/linux/drivers/mfd/tps65912-core.c

## Purpose
This shared TPS65912 core is transport-neutral. It exports the regmap configuration and a common device initialization function used by I2C and SPI frontends.

## Important APIs/Data Structures
`tps65912_cells[]` declares `tps65912-regulator` and `tps65912-gpio`. `tps65912_irqs[]` maps four interrupt status registers covering power, monitor, GPIO edge, and power-good events. `tps65912_irq_chip` uses mask/status/ack bases with stride 2 and `init_ack_masked`. `tps65912_regmap_config` exports an 8-bit regmap with MAPLE cache and a volatile range from `INT_STS` through `GPIO5`.

## Control Flow
Transport drivers allocate and fill `struct tps65912`, initialize `tps->regmap`, then call `tps65912_device_init()`. That function registers the regmap IRQ chip on `tps->irq`, obtains its IRQ domain, and adds regulator/GPIO children.

## Dependencies
The file depends on interrupt/regmap-irq support, MFD core, module exports, and `linux/mfd/tps65912.h`. It does not know whether the bus is I2C or SPI.

## Integration Points
`tps65912_regmap_config` and `tps65912_device_init()` are exported for `tps65912-i2c.c` and `tps65912-spi.c`. Child drivers consume the MFD cell names and regmap IRQ domain.

## Risks
`tps65912_device_init()` unconditionally attempts regmap IRQ setup, so a transport with no valid IRQ may fail. The volatile range is broad and includes GPIO registers, limiting cache effectiveness. Any transport-specific constraints must be represented in the frontend before calling this core.

## Test/Build Signals
Build coverage requires compiling this core with at least one transport frontend. Runtime signals are successful regmap IRQ registration, creation of regulator/GPIO children, and correct interrupt delivery from all four status banks.
