# Research: sources/linux/drivers/phy/xilinx/Kconfig

## Purpose
This Kconfig file defines the Xilinx PHY-driver menu entry for the ZynqMP high-speed gigabit transceiver driver.

## Important APIs and Data Structures
The only symbol defined here is `PHY_XILINX_ZYNQMP`, a tristate option labelled "Xilinx ZynqMP PHY driver". It depends on `ARCH_ZYNQMP || COMPILE_TEST` and selects `GENERIC_PHY`.

## Control Flow
Kconfig evaluates this entry when the parent PHY Kconfig sources the Xilinx subdirectory. If the architecture is ZynqMP or compile testing is enabled, users may build the driver in, build it as a module, or disable it. Selecting it ensures generic PHY support is enabled.

## Dependencies
The direct dependencies are ZynqMP architecture support or compile-test builds. The selected dependency is the generic PHY framework required by `phy-zynqmp.c`.

## Integration Points
The symbol is consumed by the Xilinx PHY Makefile, where `obj-$(CONFIG_PHY_XILINX_ZYNQMP)` adds `phy-zynqmp.o`. It also exposes the driver in kernel configuration UIs under the PHY drivers hierarchy.

## Risks
The option does not explicitly select clocks, PM runtime, debugfs, or OF because those are expected from broader kernel dependencies. Misconfigured builds without required base infrastructure would fail during compilation, but normal ZynqMP builds should already provide it.

## Test and Build Signals
Build testing should check `CONFIG_PHY_XILINX_ZYNQMP=y` and `=m` on `ARCH_ZYNQMP`, plus `COMPILE_TEST` on another architecture. Expected output is compilation of `phy-zynqmp.o` and availability of the `xilinx-psgtr` platform driver.
