# Research: sources/linux/drivers/pmdomain/marvell/Makefile

## Purpose
This Makefile maps the Marvell PXA1908 PM-domain Kconfig symbol to its power-controller object.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_PXA1908_PM_DOMAINS) += pxa1908-power-controller.o`.

## Control Flow
Kbuild includes `pxa1908-power-controller.o` when `CONFIG_PXA1908_PM_DOMAINS` is enabled. Because the symbol is tristate, the object follows the configured built-in or module form.

## Dependencies
The Makefile depends on `CONFIG_PXA1908_PM_DOMAINS`, defined in the same directory's Kconfig. Source-level requirements are selected in Kconfig rather than expressed here.

## Integration Points
This is the build connection between the Marvell PM-domain Kconfig option and the PXA1908 implementation file outside this work item's allowed source list.

## Risks
There are no composite objects or conditional sub-objects, so build selection is simple. The main risk is configuration drift: if the implementation gains extra optional files, this Makefile would need updates.

## Test/Build Signals
Verify that `CONFIG_PXA1908_PM_DOMAINS=y` builds the object into the kernel and `=m` builds a module object. A disabled symbol should leave no Marvell PM-domain objects from this Makefile.
