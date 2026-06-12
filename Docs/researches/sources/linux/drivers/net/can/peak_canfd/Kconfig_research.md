# Research: sources/linux/drivers/net/can/peak_canfd/Kconfig

## Purpose
This Kconfig file declares support for PEAK-System PCAN-PCIe FD CAN FD cards. It exposes a single PCI-dependent tristate option for the PEAK PCIe/M.2/related CAN FD family.

## Important APIs/data structures
The only symbol is `CAN_PEAK_PCIEFD`, a tristate depending on `PCI`. Its help text documents supported hardware characteristics: one or two CAN FD channels in the prose, CAN 2.0 a/b and CAN FD access, nominal bitrate up to 1 Mbit/s, data bitrate up to 12 Mbit/s, galvanic isolation, and industrial temperature range.

## Control flow
If users enable `CAN_PEAK_PCIEFD`, the Makefile links `peak_pciefd.o` from the PCI transport and common PEAK CAN FD code. If PCI is unavailable, the option is hidden.

## Dependencies
The Kconfig-level dependency is PCI. Source-level code also requires CAN dev helpers and PEAK uCAN protocol definitions from Linux CAN headers, but those are provided by the surrounding CAN driver configuration.

## Integration points
The symbol is consumed by `sources/linux/drivers/net/can/peak_canfd/Makefile`, which builds the composite `peak_pciefd` module. It integrates into the parent CAN drivers menu.

## Risks
The help text may lag actual PCI ID coverage, which includes several PEAK PCIe FD form factors. Any new transport sharing `peak_canfd.c` would need its own symbol rather than overloading this PCI-specific option.

## Test/build signals
Configuration tests should verify that `CONFIG_CAN_PEAK_PCIEFD=m` builds `peak_pciefd.ko` only when PCI support is present and that built-in mode links both component objects.
