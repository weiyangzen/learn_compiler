# Research: sources/linux/drivers/net/can/rcar/Kconfig

## Purpose
This Kconfig file declares Renesas R-Car/RZ CAN controller support. It offers separate symbols for the classic R-Car CAN controller and the R-Car CAN FD controller.

## Important APIs/data structures
The symbols are `CAN_RCAR` and `CAN_RCAR_CANFD`, both tristate and both depending on `ARCH_RENESAS || COMPILE_TEST`. The help text documents module names `rcar_can` and `rcar_canfd`. The CAN FD option notes that the driver uses CAN FD only mode, which can interoperate with CAN 2.0 nodes but does not provide a dedicated CAN 2.0 mode.

## Control flow
Kconfig exposes these options on Renesas architectures or for compile testing. Enabled symbols are consumed by the local Makefile to build `rcar_can.o` and/or `rcar_canfd.o`.

## Dependencies
The dependency on `ARCH_RENESAS || COMPILE_TEST` constrains the options to relevant SoCs while preserving broader build coverage. The actual driver source files are outside this work item, so this report only covers the selector.

## Integration points
The file is sourced by the parent CAN driver Kconfig and paired with `sources/linux/drivers/net/can/rcar/Makefile`. It controls which Renesas CAN modules become available to platform/OF matching elsewhere in the tree.

## Risks
The CAN FD help text is behaviorally important: users expecting a dedicated classic CAN mode may configure the wrong driver. Since compile-test is allowed, source files must keep architecture-specific assumptions guarded.

## Test/build signals
Configuration checks should verify both symbols as built-ins and modules on Renesas configs and under `COMPILE_TEST`. Expected module names are `rcar_can` and `rcar_canfd`.
