# Research: sources/linux/drivers/net/can/flexcan/Makefile

## Purpose
Kbuild recipe for the FlexCAN driver module. It aggregates core FlexCAN code and ethtool support under the `CONFIG_CAN_FLEXCAN` symbol.

## Important APIs/data structures
`obj-$(CONFIG_CAN_FLEXCAN) += flexcan.o` builds the module. `flexcan-objs` includes `flexcan-core.o` and `flexcan-ethtool.o`.

## Control flow
No runtime flow exists in this file. Kbuild links the listed objects when FlexCAN support is enabled.

## Dependencies
It depends on `CONFIG_CAN_FLEXCAN` from the surrounding CAN driver Kconfig and the FlexCAN implementation files named here.

## Integration points
The module composition indicates that runtime behavior is split between the controller core and ethtool support, but this file itself only participates in build integration.

## Risks
Object list omissions would remove required functionality from the final FlexCAN module. Because the Makefile is minimal, most behavioral risks live in the referenced source files outside this work item.

## Test/build signals
Build validation is enabling `CONFIG_CAN_FLEXCAN` and confirming `flexcan.o` links from `flexcan-core.o` and `flexcan-ethtool.o`.
