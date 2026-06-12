# Research: sources/linux/drivers/pmdomain/xilinx/Kconfig

## Purpose
This Kconfig file enables the ZynqMP generic PM domain provider.

## Important APIs/data structures
`ZYNQMP_PM_DOMAINS` is a bool option, defaults to yes, depends on `PM` and `ZYNQMP_FIRMWARE`, and selects `PM_GENERIC_DOMAINS`.

## Control flow
During configuration, enabling the option causes the Xilinx pmdomain Makefile to compile the ZynqMP PM domain object.

## Dependencies
The firmware dependency supplies the ZynqMP PM API used by the driver. `PM` and `PM_GENERIC_DOMAINS` are required for Linux genpd integration.

## Integration points
The symbol drives `drivers/pmdomain/xilinx/Makefile` and sits in the Xilinx pmdomain configuration area.

## Risks
Defaulting to yes means any unmet or overly broad dependency would affect many ZynqMP firmware builds. Disabling it removes genpd-based power management for devices under the firmware node.

## Test/build signals
Expected signals are `CONFIG_ZYNQMP_PM_DOMAINS=y`, selected generic PM domains, and compilation of `zynqmp-pm-domains.o`.
