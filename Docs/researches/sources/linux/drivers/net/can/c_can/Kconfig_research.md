# Research: sources/linux/drivers/net/can/c_can/Kconfig

## Purpose
This file defines Kconfig symbols for the Bosch C_CAN/D_CAN controller family and its bus-specific frontends.

## Important APIs/data structures
The menu symbol `CAN_C_CAN` enables the shared core object. Under it, `CAN_C_CAN_PLATFORM` enables platform-bus integration and `CAN_C_CAN_PCI` enables PCI integration. `CAN_C_CAN_PCI` depends on `PCI`; the family menu depends on `HAS_IOMEM`.

## Control flow
When `CAN_C_CAN` is enabled, the common `c_can` module is eligible for build. Users may independently select the platform or PCI wrapper, each of which links against exported helpers from the common core.

## Dependencies
The family depends on memory-mapped I/O. The PCI frontend additionally depends on the PCI subsystem. Common SocketCAN dependencies are inherited from the parent CAN menu, where this submenu is sourced inside `CAN_NETLINK`.

## Integration points
`drivers/net/can/Kconfig` sources this file. `c_can/Makefile` consumes the symbols to build `c_can.o`, `c_can_platform.o`, and `c_can_pci.o`.

## Risks
The split between common core and bus wrappers means enabling a wrapper without the core would break linking, so symbol relationships must remain aligned with the Makefile. Missing architecture or clock dependencies would show up as compile-test failures in the platform wrapper.

## Test/build signals
Useful signals include configs with only `CAN_C_CAN`, with platform enabled, with PCI enabled, and with both frontends as modules. Link tests should verify that the wrappers resolve exported `alloc_c_can_dev()`, `register_c_can_dev()`, and related symbols.
