# Research: sources/linux/drivers/pinctrl/cirrus/Makefile

## Purpose
This Makefile builds the Cirrus Logic pinctrl drivers and assembles the Madera common driver with optional chip-specific descriptor objects. It maps Kconfig symbols to standalone objects and to the `pinctrl-madera.o` composite object.

## Important APIs/Data Structures
`obj-$(CONFIG_PINCTRL_CS42L43)` and `obj-$(CONFIG_PINCTRL_LOCHNAGAR)` build standalone platform drivers. `pinctrl-madera-objs` always includes `pinctrl-madera-core.o`, then conditionally appends CS47L15/35/85/90/92 descriptor objects using `ifeq` checks. `obj-$(CONFIG_PINCTRL_MADERA)` links the composite object.

## Control Flow
Kbuild evaluates the conditional blocks after configuration. If a chip-specific boolean is `y`, its descriptor object is linked into `pinctrl-madera.o`; otherwise the common probe's `IS_ENABLED()` branch for that chip cannot provide a descriptor.

## Dependencies
The file depends on Kbuild multi-object module semantics and the Kconfig symbols from the Cirrus Kconfig fragment. It assumes chip descriptor symbols are built-in booleans rather than modules because they are linked into the Madera composite object.

## Integration Points
The standalone objects correspond to `pinctrl-cs42l43.c` and `pinctrl-lochnagar.c`. The Madera composite links `pinctrl-madera-core.c`, `pinctrl-madera.h` users, and the selected CS47Lxx table files.

## Risks
If a chip descriptor object is not included, the common Madera probe will fail for that codec type. The `ifeq (...,y)` pattern means module-valued chip-specific symbols would not append objects, so the Kconfig booleans must remain boolean/built-in style. Object-name drift must be kept synchronized with source files.

## Test/Build Signals
Build signals are `pinctrl-cs42l43.o`, `pinctrl-lochnagar.o`, and `pinctrl-madera.o` containing the expected descriptor objects for enabled chip booleans. A useful validation is to build all Cirrus pinctrl options and inspect the composite object dependency list.
