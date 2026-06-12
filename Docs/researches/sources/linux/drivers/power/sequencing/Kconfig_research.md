# Research: sources/linux/drivers/power/sequencing/Kconfig

## Purpose
Defines the power sequencing subsystem menu and provider driver symbols for Qualcomm WCN PMUs, T-HEAD TH1520 GPU sequencing, and PCIe M.2 connector sequencing.

## Important APIs/Data Structures
The central symbol is `POWER_SEQUENCING`, a tristate menu gate. Provider symbols include `POWER_SEQUENCING_QCOM_WCN`, `POWER_SEQUENCING_TH1520_GPU`, and `POWER_SEQUENCING_PCIE_M2`, with dependencies on OF/COMPILE_TEST, auxiliary bus, PCI, serial device bus, and `OF_DYNAMIC` as needed.

## Control Flow
When the menu gate is enabled, Kconfig exposes provider choices. Defaults and dependencies constrain where each provider can be built, and `POWER_SEQUENCING_PCIE_M2` selects `OF_DYNAMIC` because it creates device-tree nodes at runtime.

## Dependencies
Depends on Kconfig, architecture symbols, OF, PCI, SERIAL_DEV_BUS, AUXILIARY_BUS, and compile-test symbols.

## Integration Points
Its symbols are consumed by `drivers/power/sequencing/Makefile`, which always builds the core for `POWER_SEQUENCING` and adds provider objects for enabled symbols.

## Risks
Incorrect dependencies can expose providers without required bus or DT mutation APIs. The core is tristate, so providers and consumers must link against matching module/built-in availability.

## Test/Build Signals
Build signals include Kconfig parse success, module/built-in combinations for the core and providers, and compile-test coverage for providers on non-native architectures.
