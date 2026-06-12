# Research: sources/linux/drivers/phy/Kconfig

## Purpose

This Kconfig file defines the top-level Linux PHY subsystem menu. It exposes generic PHY framework options, common helper/test options, several root-level PHY drivers, and sources all vendor-specific PHY Kconfig files.

## Important APIs/Data Structures

- `PHY_COMMON_PROPS` enables helpers for parsing common devicetree PHY properties.
- `PHY_COMMON_PROPS_TEST` builds KUnit tests for the common property helpers.
- `GENERIC_PHY` enables the generic PHY framework core.
- `GENERIC_PHY_MIPI_DPHY` selects `GENERIC_PHY` and enables generic MIPI D-PHY helpers.
- Individual root configs select required frameworks such as `GENERIC_PHY`, `USB_PHY`, `USB_COMMON`, `MULTIPLEXER`, `REGULATOR`, or `REGMAP` indirectly through driver Kconfigs.

## Control Flow

- The file opens `menu "PHY Subsystem"` and declares core options first.
- Root-level drivers such as Airoha PCIe, CAN transceiver, Google USB, Intel LGM USB, NXP LPC18xx, PTN3222, Pistachio USB, Synopsys eUSB2, and X-Gene are declared directly.
- Vendor Kconfig files are sourced in a long list, including Allwinner and Amlogic.
- The menu closes with `endmenu`.

## Dependencies

- Depends on architecture symbols, `OF`, `HAS_IOMEM`, `USB_SUPPORT`, `TYPEC`, `I2C`, `KUNIT`, and other subsystem symbols according to each driver.
- Sourced vendor files must exist under `drivers/phy/<vendor>/Kconfig`.

## Integration Points

- This file is the primary configuration entry point for `drivers/phy/Makefile`.
- Consumer drivers select `GENERIC_PHY` or helper symbols to use the PHY provider/consumer APIs.
- KUnit integrates through `PHY_COMMON_PROPS_TEST`.

## Risks

- Missing `select GENERIC_PHY` in a driver config can allow a driver to build without its core framework.
- Over-broad dependencies can hide useful compile-test coverage; under-specified dependencies can break randconfig builds.
- Vendor source ordering can affect menu organization and symbol discoverability.

## Test/Build Signals

- `make menuconfig` should show a coherent PHY Subsystem menu.
- `COMPILE_TEST` and randconfig builds should validate dependency correctness.
- Enabling `PHY_COMMON_PROPS_TEST` with KUnit should build the common property tests.
- Enabling `GENERIC_PHY` should cause the vendor subdirectories to participate in the build via the top-level Makefile.
