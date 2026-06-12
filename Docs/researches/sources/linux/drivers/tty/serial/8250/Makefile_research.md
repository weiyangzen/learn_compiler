# Research: sources/linux/drivers/tty/serial/8250/Makefile

## Purpose
This Makefile translates 8250 Kconfig symbols into kernel objects. It separates the main 8250 driver, the shared base-port implementation, optional helper libraries, early console support, and many bus/platform-specific 8250-compatible drivers.

## Important APIs And Data Structures
- `obj-$(CONFIG_SERIAL_8250) += 8250.o` builds the main driver object from `8250_core.o`, `8250_platform.o`, and optionally `8250_pnp.o`.
- `obj-$(CONFIG_SERIAL_8250) += 8250_base.o` builds the common base object from `8250_port.o` plus optional `8250_dma.o`, `8250_dwlib.o`, `8250_fintek.o`, `8250_pcilib.o`, and `8250_rsa.o`.
- `obj-$(CONFIG_SERIAL_8250_CONSOLE) += 8250_early.o` adds early console support.
- Work-item-specific object mappings include `8250_pxa.o`, `8250_rt288x.o`, `serial_cs.o`, `8250_uniphier.o`, and `8250_tegra.o`.
- `CFLAGS_8250_ingenic.o` adds the dtc libfdt include path for that one object.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_*)` assignment and includes the selected object in either built-in or module output according to the symbol value. Composite objects such as `8250.o` and `8250_base.o` aggregate their `*-y` and conditional `*-$(CONFIG_*)` parts. The `ifeq ($(CONFIG_SERIAL_8250),y)` guard limits `8250_ce4100.o` to built-in base-driver builds.

## Dependencies
- Depends on symbols defined in `drivers/tty/serial/8250/Kconfig`.
- Relies on Kbuild composite object syntax for `8250-y` and `8250_base-y`.
- Consumed from the top-level serial Makefile through `obj-y += 8250/`, so the directory is entered for every serial build but produces objects only for enabled symbols.

## Integration Points
- `8250_port.c` becomes part of `8250_base.o`, which is shared by the broader 8250 implementation.
- RSA support is linked into `8250_base.o` rather than as a standalone platform module, matching its operation-table patching role.
- Platform and bus-specific files are emitted as independent objects or modules keyed by their Kconfig symbols.
- Console early support is separated from the main driver, reflecting the Kconfig requirement that serial console support is built in.

## Risks
- Adding a new Kconfig symbol without a matching Makefile entry silently prevents the driver from building.
- Moving shared helper objects between `8250.o` and `8250_base.o` can create or resolve module dependency cycles; `8250_rsa.c` explicitly depends on this split.
- Conditional composite entries inherit built-in/module behavior from the parent object, which may surprise if a helper is expected to be independently modular.
- The `CONFIG_X86_INTEL_CE` special case builds only when `SERIAL_8250=y`, not when it is a module.

## Test/Build Signals
- Build signal: `CONFIG_SERIAL_8250=y/m` should produce both `8250` and `8250_base` composites.
- Build signal: toggling `CONFIG_SERIAL_8250_RSA` should add or remove `8250_rsa.o` from `8250_base`.
- Build signal: toggling `CONFIG_SERIAL_8250_PXA`, `CONFIG_SERIAL_8250_RT288X`, `CONFIG_SERIAL_8250_CS`, `CONFIG_SERIAL_8250_UNIPHIER`, and `CONFIG_SERIAL_8250_TEGRA` should compile exactly the listed source files from this work item.
- Build signal: `CONFIG_SERIAL_8250_CONSOLE` should add `8250_early.o`.
