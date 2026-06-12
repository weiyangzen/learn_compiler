# Research: sources/linux/drivers/peci/Kconfig

## Purpose
Defines top-level Kconfig options for Platform Environment Control Interface support and the PECI CPU auxiliary-device driver.

## Important APIs/data structures
Introduces `menuconfig PECI` as a tristate root option and `config PECI_CPU`, which selects `AUXILIARY_BUS`. It sources `drivers/peci/controller/Kconfig` when PECI is enabled.

## Control flow
Kconfig flow is hierarchical: enabling PECI opens the submenu, allows selection of `PECI_CPU`, and includes hardware controller driver choices. If PECI is disabled, controller options are not presented through this path.

## Dependencies
Depends on Kconfig infrastructure and downstream controller Kconfig files. `PECI_CPU` depends on the top-level PECI menu and selects the auxiliary bus framework.

## Integration points
Drives which objects in `drivers/peci/Makefile` and `drivers/peci/controller/Makefile` are built. Controller drivers provide transport; `PECI_CPU` creates auxiliary devices for consumers such as monitoring drivers.

## Risks
Selecting `PECI_CPU` without a controller driver yields CPU-device support but no hardware bus access. Help text targets Intel platform BMC kernels, so non-BMC builds should generally leave it disabled unless testing.

## Test/build signals
Configuration symbols `CONFIG_PECI` and `CONFIG_PECI_CPU` determine whether `peci.o` and `peci-cpu.o` build as built-in or modules. Menu visibility of controller options confirms the source inclusion.
