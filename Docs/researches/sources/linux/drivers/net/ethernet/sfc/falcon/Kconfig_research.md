# Research: sources/linux/drivers/net/ethernet/sfc/falcon/Kconfig

## Purpose

This Kconfig fragment defines user-visible kernel configuration switches for the Solarflare SFC4000/Falcon driver and its optional MTD support. It controls whether the Falcon driver can be built and whether onboard flash/EEPROM devices are exposed through the kernel MTD subsystem.

## Important APIs/data structures

- `config SFC_FALCON` is a tristate option named "Solarflare SFC4000 support". It builds the driver built-in, as a module, or not at all.
- `config SFC_FALCON_MTD` is a bool option named "Solarflare SFC4000 MTD support". It conditionally includes flash/EEPROM MTD support.
- Dependency and select statements encode build requirements: `PCI` is required; `MDIO`, `CRC32`, `I2C`, and `I2C_ALGOBIT` are selected for the base driver.

## Control flow

Kconfig has declarative dependency flow rather than runtime flow. Enabling `SFC_FALCON` makes the driver eligible for compilation. Enabling `SFC_FALCON_MTD` is allowed only when the base driver and MTD constraints are satisfied, and it defaults to `y` when available.

## Dependencies

`SFC_FALCON` depends on PCI support. It selects MDIO and I2C-related infrastructure required by the driver and PHY/board support code. `SFC_FALCON_MTD` depends on both `SFC_FALCON` and `MTD`, and it rejects the invalid combination where the Falcon driver is built in while MTD is modular.

## Integration points

The options feed the Falcon `Makefile`: `CONFIG_SFC_FALCON` controls building `sfc-falcon.o`, while `CONFIG_SFC_FALCON_MTD` controls inclusion of `mtd.o`. The module name promised by the help text is `sfc-falcon`.

## Risks

- The MTD dependency expression is important because a built-in driver cannot depend at runtime on a modular MTD core.
- `select` forces dependencies on behalf of the user; if selected subsystems change their own dependencies, this fragment may need adjustment.
- The help text focuses on SFC4000 10G cards, so support for additional compatible IDs would need documentation updates here.

## Test/build signals

Build validation should cover `SFC_FALCON=y`, `SFC_FALCON=m`, `SFC_FALCON_MTD=y`, and MTD-disabled configurations. Expected signals are correct creation of the `sfc-falcon` module when modular, inclusion of `mtd.o` only when `CONFIG_SFC_FALCON_MTD` is enabled, and no Kconfig dependency warnings for built-in/module combinations.
