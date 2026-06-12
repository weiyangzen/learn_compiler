# Research: sources/linux/drivers/net/phy/aquantia/Kconfig

## Purpose

This file defines the `AQUANTIA_PHY` Kconfig symbol for Aquantia/Marvell multi-gigabit PHY driver support. It isolates the Aquantia family option from the large parent PHY Kconfig file.

## Important APIs/Data Structures

- `config AQUANTIA_PHY` is a tristate option with the prompt "Aquantia PHYs".
- The symbol selects `CRC_ITU_T`, which is required by the firmware-loading code for firmware and mailbox CRC validation.
- The help text identifies support for AQ1202, AQ2104, AQR105, and AQR405, while the implementation file supports additional related IDs.

## Control Flow

The parent PHY Kconfig sources this file from the MII PHY device driver list. When `AQUANTIA_PHY` is enabled, Kbuild descends into `drivers/net/phy/aquantia/` and builds the composite Aquantia driver.

## Dependencies

This Kconfig fragment depends on the surrounding `if PHYLIB` context in the parent file. It has no direct `depends on` clauses, but its selected CRC helper is needed by `aquantia_firmware.c`.

## Integration Points

The symbol is consumed by `sources/linux/drivers/net/phy/Makefile` as `obj-$(CONFIG_AQUANTIA_PHY) += aquantia/` and by the Aquantia subdirectory Makefile as the final module object selector.

## Risks

The help text is narrower than the current driver table in `aquantia_main.c`, which can mislead configuration users. Because `CRC_ITU_T` is selected here, removing or bypassing this symbol would break firmware CRC code at link time.

## Test/Build Signals

The main signal is `CONFIG_AQUANTIA_PHY=m/y` selecting `CRC_ITU_T` and causing `aquantia.o` to be built from its subdirectory object list. Kconfig warning-free resolution under `allmodconfig` is the expected validation.
