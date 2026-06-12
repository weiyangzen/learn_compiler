# Research: sources/linux/drivers/pinctrl/ti/Makefile

## Purpose

This Makefile connects the TI pinctrl directory's Kconfig symbol to its compiled object. It builds the TI IO Delay pinconf driver object when `CONFIG_PINCTRL_TI_IODELAY` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_PINCTRL_TI_IODELAY) += pinctrl-ti-iodelay.o` is the only build rule.
- The rule follows the standard kbuild pattern where `y` links the object into the built-in kernel image and `m` builds it as a loadable module.

## Control Flow

During kbuild, the value of `CONFIG_PINCTRL_TI_IODELAY` expands the `obj-*` assignment. If the symbol is unset, no TI IO delay object is compiled from this directory. If set to built-in or module, kbuild compiles `pinctrl-ti-iodelay.c` into `pinctrl-ti-iodelay.o` and links it accordingly.

## Dependencies

The Makefile depends on the Kconfig symbol defined in the sibling `Kconfig`. It also depends on kbuild's conventional mapping from `.o` entries to `.c` source files. No other objects are listed here.

## Integration Points

- Integrates the TI IO delay driver source with the kernel build.
- Receives its enable/disable state from `CONFIG_PINCTRL_TI_IODELAY`.
- Produces the object that contains the platform driver, OF match table, and module metadata from `pinctrl-ti-iodelay.c`.

## Risks

- A typo in the object name would make Kconfig enablement ineffective.
- Additional TI pinctrl drivers would need explicit object lines; this Makefile currently builds only the IO delay driver.
- Build coverage for this directory is entirely tied to the single Kconfig symbol.

## Test/Build Signals

The primary signal is that enabling `CONFIG_PINCTRL_TI_IODELAY` causes `pinctrl-ti-iodelay.o` to be compiled and linked or packaged as a module. Disabling the symbol should omit the object. A clean `make` with the symbol as `y` and `m` validates the Makefile path.
