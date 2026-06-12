# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-madera.h

## Purpose
This header defines the descriptor interface between Madera chip-specific pin-group files and the shared Madera pinctrl core. It also declares the exported chip descriptors used by the common probe.

## Important APIs/Data Structures
`struct madera_pin_groups` stores a group name, pin array, and pin count. `struct madera_pin_chip` stores a chip's total pin count plus its alternate-function group table and count. `struct madera_pin_private` stores runtime common-core state: parent `struct madera`, selected chip descriptor, device, and pinctrl device. The header declares `cs47l15_pin_chip`, `cs47l35_pin_chip`, `cs47l85_pin_chip`, `cs47l90_pin_chip`, and `cs47l92_pin_chip`.

## Control Flow
The header has no runtime control flow. Chip files define the declared descriptors; `pinctrl-madera-core.c` selects one at probe and then uses the struct fields for group enumeration, muxing, and group pin configuration.

## Dependencies
It depends on the Madera core type being available to C files that include it and on chip descriptor objects being linked when their config symbols are enabled. It is the compile-time contract for the listed Madera source files.

## Integration Points
All CS47Lxx descriptor files include this header. The common core includes it to access descriptor types, runtime private state, and extern declarations.

## Risks
Changing struct layouts affects every chip descriptor and the common core. The extern declarations must stay synchronized with Makefile/Kconfig linkage; declaring a descriptor without linking the object would create link failures if the common core references it in an enabled branch.

## Test/Build Signals
Successful builds of `pinctrl-madera-core.o` plus each selected descriptor object validate the header contract. Runtime validation is indirect through successful common-core probe and correct group enumeration for each chip descriptor.
