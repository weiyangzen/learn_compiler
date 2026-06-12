# Research: sources/linux/drivers/mfd/rsmu_spi.c

## Purpose
This file is the SPI frontend for Renesas/IDT SMU ClockMatrix and Sabre devices. It implements custom paged register reads/writes over 4-wire SPI and delegates common child registration to the RSMU core.

## Important APIs/Data Structures
`rsmu_spi_probe()` allocates and initializes `struct rsmu_ddata`. Low-level access is implemented by `rsmu_read_device()` and `rsmu_write_device()`. `rsmu_write_page_register()` handles ClockMatrix and Sabre page-register formats, while `rsmu_reg_read()` and `rsmu_reg_write()` are used as regmap bus callbacks. Regmap configs are `rsmu_cm_regmap_config` and `rsmu_sabre_regmap_config`.

## Control Flow
Probe selects a config from the SPI device ID, initializes a custom regmap with `devm_regmap_init()`, then calls `rsmu_core_init()`. Each register access writes the page register if the target page differs from `rsmu->page`, masks the low address bits into the offset byte, and performs a SPI sync transfer. Remove calls `rsmu_core_exit()`.

## Dependencies
The driver depends on SPI core, regmap custom callbacks, MFD core, and shared RSMU definitions. It supports `RSMU_CM` and `RSMU_SABRE`; SnowLotus exists in the I2C frontend but is not supported here.

## Integration Points
SPI IDs and OF compatibles cover `idt,8a34000`, `idt,8a34001`, `idt,82p33810`, and `idt,82p33811`. The common core exposes PHC and cdev children after the SPI regmap is live.

## Risks
Page state is cached in `rsmu->page`, so concurrent page-changing access must be serialized by consumers. The read path uses fixed-size stack buffers sized by max transfer count and copies out `rsp[1..]` because SPI read returns a dummy first byte. Unsupported types fail early with `-ENODEV`.

## Test/Build Signals
Build coverage needs SPI, regmap, and the RSMU core. Runtime signals include successful SPI register reads with the read bit set, correct page-register programming for CM and Sabre, and successful child creation from `subsys_initcall()`.
