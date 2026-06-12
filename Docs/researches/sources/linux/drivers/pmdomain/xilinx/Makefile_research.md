# Research: sources/linux/drivers/pmdomain/xilinx/Makefile

## Purpose
This Makefile builds the Xilinx ZynqMP power-domain provider when configured.

## Important APIs/data structures
The key rule is `obj-$(CONFIG_ZYNQMP_PM_DOMAINS) += zynqmp-pm-domains.o`.

## Control flow
The object is included in the build only when `CONFIG_ZYNQMP_PM_DOMAINS` is enabled.

## Dependencies
Kconfig enforces firmware and PM dependencies; the Makefile only consumes the symbol.

## Integration points
The object registers the platform driver named `zynqmp_power_controller`, which publishes PM domains on the firmware node.

## Risks
Symbol or filename mismatches would drop ZynqMP domain support from builds.

## Test/build signals
A ZynqMP PM domain build should compile `drivers/pmdomain/xilinx/zynqmp-pm-domains.o`.
