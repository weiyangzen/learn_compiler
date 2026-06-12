# Research: sources/linux/drivers/atm/Kconfig

## Purpose

This Kconfig file defines the ATM driver submenu under `drivers/` and currently exposes the configuration entry for the Solos ADSL2+ PCI card driver.

## Important APIs And Data Structures

- `menuconfig ATM_DRIVERS` gates the whole ATM driver submenu on `NETDEVICES && ATM` and defaults it to `y`.
- `config ATM_SOLOS` is a tristate option for the Solos PCI driver, depends on `PCI`, and selects `FW_LOADER`.

## Control Flow

There is no runtime control flow. The file controls build-time visibility and dependency resolution for ATM drivers.

## Dependencies

- Depends on the networking stack (`NETDEVICES`) and ATM core (`ATM`) for the submenu.
- `ATM_SOLOS` depends on PCI support and requires firmware-loader infrastructure via `select FW_LOADER`.

## Integration Points

- Enables compilation of `solos-pci.o` through the matching `drivers/atm/Makefile` rule.
- The `FW_LOADER` selection matches the runtime firmware-upgrade and flash-update paths implemented in `solos-pci.c`.

## Risks

- Kconfig is small, but an incorrect dependency or missing `FW_LOADER` selection would strand the driver without firmware-loading support.
- Because the submenu defaults to `y`, regressions can appear in broader kernel configuration coverage than a niche menu would normally get.

## Test/Build Signals

- Build coverage should include `CONFIG_ATM_SOLOS=m` and `=y` with `ATM` and `NETDEVICES` enabled.
- Kconfig validation is primarily whether the symbol appears only when PCI and ATM prerequisites are met.
