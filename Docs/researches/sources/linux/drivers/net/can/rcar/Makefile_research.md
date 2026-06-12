# Research: sources/linux/drivers/net/can/rcar/Makefile

## Purpose
This Makefile maps Renesas R-Car CAN Kconfig symbols to their driver objects.

## Important APIs/data structures
The important entries are `obj-$(CONFIG_CAN_RCAR) += rcar_can.o` and `obj-$(CONFIG_CAN_RCAR_CANFD) += rcar_canfd.o`. Each object builds as its own module or built-in component depending on the Kconfig symbol.

## Control flow
During kbuild, enabling the classic R-Car CAN symbol appends `rcar_can.o`; enabling the CAN FD symbol appends `rcar_canfd.o`. There is no composite object in this directory.

## Dependencies
The Makefile depends on the Kconfig file to restrict builds to Renesas or compile-test configurations. The actual object sources are not part of this work item, so dependencies beyond the object mapping are not visible here.

## Integration points
The parent CAN Makefile includes this directory when Renesas CAN support is configured. The object names correspond to module names documented in Kconfig.

## Risks
Changing object names would break module naming and possibly platform driver aliases. Since the classic and FD drivers are independent objects, shared code would need to be factored explicitly if added later.

## Test/build signals
Build validation should confirm that `CONFIG_CAN_RCAR=m` emits `rcar_can.ko`, `CONFIG_CAN_RCAR_CANFD=m` emits `rcar_canfd.ko`, and built-in configurations link both objects when both symbols are enabled.
