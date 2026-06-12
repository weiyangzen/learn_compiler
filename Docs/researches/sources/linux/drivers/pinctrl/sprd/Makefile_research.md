# Research: sources/linux/drivers/pinctrl/sprd/Makefile

## Purpose

This Makefile maps Spreadtrum pinctrl Kconfig symbols to compiled object files. It is the build-system companion to `sources/linux/drivers/pinctrl/sprd/Kconfig`.

## Important APIs/Data Structures

- `obj-$(CONFIG_PINCTRL_SPRD) += pinctrl-sprd.o` builds the common Spreadtrum pinctrl core when the common Kconfig symbol is enabled.
- `obj-$(CONFIG_PINCTRL_SPRD_SC9860) += pinctrl-sprd-sc9860.o` builds the SC9860-specific pinctrl driver when its Kconfig option is enabled.
- The `obj-$()` pattern is the kernel build system's standard conditional object mechanism.

## Control Flow

There is no runtime flow. During kernel build, Kbuild expands `obj-y` and `obj-m` based on the configured tristate values. If `PINCTRL_SPRD` is built-in or modular, `pinctrl-sprd.o` is included accordingly. If `PINCTRL_SPRD_SC9860` is enabled, `pinctrl-sprd-sc9860.o` is included accordingly.

Because the Kconfig entry for SC9860 selects `PINCTRL_SPRD`, enabling the SoC-specific object should also include the common object.

## Dependencies

This file depends on Kbuild semantics and the configuration symbols defined in the local Kconfig. It assumes source files named `pinctrl-sprd.c` and `pinctrl-sprd-sc9860.c` exist in the same directory, but those files are outside this work item's listed source scope and were not researched.

## Integration Points

- Integrates directly with `sources/linux/drivers/pinctrl/sprd/Kconfig`.
- Integrates with the wider kernel build by contributing objects to the current directory's `obj-*` lists.
- Encodes the split between common Spreadtrum pinctrl support and the SC9860 SoC-specific driver.

## Risks

- If Kconfig symbols are renamed, the Makefile must be updated in lockstep or objects will stop building.
- If a future driver selects `PINCTRL_SPRD` but needs additional common objects, this Makefile must grow accordingly.
- The file has no comments explaining object relationships, so maintainers must infer that SC9860 depends on the common object from Kconfig.

## Test/Build Signals

- With `CONFIG_PINCTRL_SPRD=y`, Kbuild should include `pinctrl-sprd.o`.
- With `CONFIG_PINCTRL_SPRD_SC9860=m`, Kbuild should include `pinctrl-sprd-sc9860.o` as a module and also include the common object through the selected common symbol.
- A compile-test configuration with `OF=y` and `COMPILE_TEST=y` should be able to build the SC9860 object path.
