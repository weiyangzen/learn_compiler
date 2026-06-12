# Research: sources/linux/drivers/ipack/carriers/Makefile

## Purpose
This Makefile compiles the TEWS TPCI-200 carrier driver when its Kconfig option is enabled.

## Important APIs/data structures
The only rule is `obj-$(CONFIG_BOARD_TPCI200) += tpci200.o`.

## Control flow
Kbuild descends into the carriers directory from the parent IPack Makefile, then includes `tpci200.o` only for a built-in or modular `CONFIG_BOARD_TPCI200`.

## Dependencies
The rule depends on `BOARD_TPCI200`, which in Kconfig depends on `IPACK_BUS` and `PCI`.

## Integration points
This is the build link between the carrier Kconfig option and `tpci200.c`, whose driver provides a PCI-backed IPack bus.

## Risks
There is no additional guard in the Makefile; invalid dependency combinations must be prevented by Kconfig. Any new carrier added here should use its own Kconfig-controlled object rule.

## Test/build signals
`CONFIG_BOARD_TPCI200=m` should emit a module object for `tpci200`; disabled configuration should leave this directory with no compiled carrier object.
