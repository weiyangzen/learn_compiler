# Research: sources/linux/drivers/fpga/dfl-n3000-nios.c

## Purpose
This driver binds to the Intel PAC N3000 DFL FME private feature with feature id `0xd`. It exposes Nios firmware and retimer status through sysfs, waits for the embedded Nios core to finish one-time retimer initialization, and instantiates an Altera SPI controller so the MAX10 BMC on the shared SPI bus can be accessed by child drivers.

## Important APIs/Data Structures
`struct n3000_nios` stores the DFL MMIO base, indirect `regmap`, device pointer, and created `subdev_spi_altera` platform device. Sysfs attributes include `nios_fw_version`, `retimer_A_mode`, `retimer_B_mode`, and `fec_mode`. `n3000_nios_regbus_cfg` supplies custom regmap read/write callbacks over the NIOS_SPI control/status registers. `m10_n3000_info` describes the MAX10 SPI child device.

## Control Flow
`n3000_nios_probe()` maps the DFL resource, initializes the indirect regmap, runs `n3000_nios_init_done_check()`, and then creates the Altera SPI controller. The init check reads firmware version, optionally writes `N3000_NIOS_INIT_START` plus RS FEC request fields for firmware version 3 or newer, polls `N3000_NIOS_INIT_DONE`, then validates both Parkvale retimer mode-status registers. Regmap access writes a read or write command to `N3000_NS_CTRL`, polls `N3000_NS_STAT_RW_VAL`, and extracts read data from `N3000_NS_STAT_RD_DATA`.

## Dependencies
The file depends on the DFL bus (`struct dfl_driver`, `struct dfl_device_id`), MMIO helpers, `regmap`, and the Altera SPI platform-data interface from `linux/spi/altera.h`. It also relies on DFL core enumeration to provide the private feature MMIO resource and on the SPI subsystem to bind the resulting MAX10 child.

## Integration Points
The driver registers with `module_dfl_driver()`, matching `{ FME_ID, FME_FEATURE_ID_N3000_NIOS }`. It bridges DFL hardware discovery to SPI device creation by registering `subdev_spi_altera` with `m10-n3000` board info. The MAX10 BMC secure-update driver can later bind to that SPI child.

## Risks
The indirect register bus uses a loop-count timeout for performance, so timing assumptions are hardware-sensitive. The driver intentionally continues in some Nios/retimer error states so recovery firmware can still be programmed through the BMC; this means sysfs may expose a controller even when retimers are uninitialized. FEC mode is hard-coded to RS for all links during initialization, not user-selectable.

## Test/Build Signals
Build coverage requires DFL support, the Altera SPI controller support, regmap, and this DFL private feature driver. Runtime signals are sysfs reads of the four attributes, successful creation/removal of the Altera SPI child, `NIOS_INIT_DONE` polling logs, and downstream MAX10 BMC probe success.
