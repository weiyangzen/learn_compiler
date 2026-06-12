# Research: sources/linux/drivers/net/pse-pd/Kconfig

## Purpose
This Kconfig file defines the build-time menu for Ethernet Power Sourcing Equipment support. It gates the generic PSE controller framework and individual PSE controller drivers for regulator-backed, Microchip PD692x0, Skyworks Si3474, and TI TPS23881 implementations.

## Important APIs/Data Structures
- `menuconfig PSE_CONTROLLER` is the top-level boolean and depends on `REGULATOR`.
- `PSE_REGULATOR` is a tristate simple regulator-based PSE controller.
- `PSE_PD692X0` is a tristate I2C driver and selects `FW_LOADER` plus `FW_UPLOAD`.
- `PSE_SI3474` is a tristate I2C driver for Skyworks Si3474.
- `PSE_TPS23881` is a tristate I2C driver for TI TPS23881.

## Control Flow
The file has declarative Kconfig flow: the subordinate driver symbols are visible only inside `if PSE_CONTROLLER`. Selecting a chip driver causes Makefile objects to be considered only when the top-level controller framework is enabled.

## Dependencies
The PSE framework depends on the regulator subsystem. The chip drivers depend on I2C. PD692x0 additionally selects firmware loader and firmware upload infrastructure because the source driver registers a firmware upload path.

## Integration Points
These symbols feed `drivers/net/pse-pd/Makefile` object selection. They also control whether code exporting PSE controller APIs and chip-specific I2C modules is compiled for the kernel or as loadable modules.

## Risks
Because `PSE_CONTROLLER` is a boolean, enabling a module-style child still requires the core framework to be built in rather than absent. Missing `REGULATOR` or `I2C` silently hides options. Help text describes drivers as regulator based even where the implementation has additional I2C firmware and matrix-management behavior.

## Test/Build Signals
Expected build signals are config visibility under networking device drivers, `pse_core.o` present when `PSE_CONTROLLER=y`, and module names `pse_regulator`, `pd692x0`, `si3474`, and `tps23881` when their tristate symbols are built as modules.
