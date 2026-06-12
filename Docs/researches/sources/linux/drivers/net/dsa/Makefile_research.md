# Research: sources/linux/drivers/net/dsa/Makefile

## Purpose
This Makefile maps DSA Kconfig symbols to build objects and descends into DSA driver subdirectories. It is the build glue for the DSA drivers declared by the sibling Kconfig file.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_...)` entries and composite object definitions. Examples include `bcm-sf2-objs := bcm_sf2.o bcm_sf2_cfp.o` and direct mappings such as `obj-$(CONFIG_NET_DSA_MT7530) += mt7530.o`. Subdirectories are included with unconditional `obj-y += b53/`, `hirschmann/`, `microchip/`, `ocelot/`, `qca/`, `realtek/`, `sja1105/`, and others; each subdirectory's own Makefile gates object compilation with its local config symbols.

## Control flow
Kbuild evaluates this file after configuration. Enabled `CONFIG_NET_DSA_*` symbols add their objects to the current directory build, while subdirectories are always visited so their own config-controlled objects can be considered. Composite objects are linked from their named components before becoming a module or built-in object.

## Dependencies
This file depends on Kbuild conventions and on the symbols declared in `drivers/net/dsa/Kconfig` and sourced sub-Kconfigs. Object names must match local source filenames and subdirectory names.

## Integration points
For this work item, the key integration is `obj-y += b53/`, which delegates B53 object selection to `drivers/net/dsa/b53/Makefile`. Top-level Broadcom SF2 also selects `B53` in Kconfig, so SF2 builds can rely on B53 common support being built from the subdirectory.

## Risks
Object/config mismatches cause missing driver builds or link failures. Unconditional subdirectory traversal is normal, but each subdirectory must preserve proper config guards to avoid compiling code without dependencies. Composite object lists must stay synchronized with source file renames.

## Test/build signals
Build validation is mostly Kbuild matrix coverage: enabling each config symbol should compile the matching object, and disabling it should omit that object. For B53, a build with `CONFIG_B53=m` should enter `b53/` and produce the B53 common module plus any selected bus-specific modules.
