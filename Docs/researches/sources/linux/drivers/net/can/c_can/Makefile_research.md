# Research: sources/linux/drivers/net/can/c_can/Makefile

## Purpose
This Makefile builds the Bosch C_CAN/D_CAN common driver and optional platform and PCI bus wrappers.

## Important APIs/data structures
The common module is declared with `obj-$(CONFIG_CAN_C_CAN) += c_can.o`. Its composite object list is `c_can-objs`, containing `c_can_ethtool.o` and `c_can_main.o`. The bus wrappers are `c_can_platform.o` and `c_can_pci.o`.

## Control flow
Kbuild links `c_can_ethtool.o` and `c_can_main.o` into the `c_can` module or built-in object when `CONFIG_CAN_C_CAN` is enabled. Platform and PCI wrappers are built independently according to their Kconfig symbols and use exported symbols from the common object.

## Dependencies
The Makefile depends on `c_can_main.c` exporting common helper symbols and on Kconfig preventing wrapper selection in invalid environments. Object names must match the source files in this directory.

## Integration points
The top-level CAN Makefile descends into this directory through `obj-$(CONFIG_CAN_C_CAN) += c_can/`. This file then defines the family-local build composition.

## Risks
Changing `c_can-objs` can alter the module contents and exported ethtool behavior. If a wrapper is built without the common object available, link failures occur. Since wrappers are separate modules/objects, symbol export annotations in `c_can_main.c` are part of the build contract.

## Test/build signals
Build with `CONFIG_CAN_C_CAN=m`, `CONFIG_CAN_C_CAN_PLATFORM=m`, and `CONFIG_CAN_C_CAN_PCI=m` verifies module composition. Built-in combinations verify link ordering and exported symbol availability.
