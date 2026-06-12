# Research: sources/linux/drivers/usb/typec/Makefile

## Purpose
This Makefile maps Type-C Kconfig symbols to core, subdirectory, and controller driver objects. It is the build glue for the Type-C class and drivers visible in the Type-C Kconfig menu.

## Important APIs/Data Structures
- `obj-$(CONFIG_TYPEC) += typec.o` builds the core Type-C composite object.
- `typec-y` lists core components: class, mux, bus, PD, retimer, and mode selection.
- `typec-$(CONFIG_ACPI)` optionally adds port mapping.
- `obj-*` lines add altmodes, TCPM, UCSI, TIPD, controller objects, and mux subdirectory based on Kconfig symbols.

## Control Flow
Kbuild evaluates enabled symbols and includes the corresponding objects or subdirectories. There is no runtime flow; ordering determines build composition.

## Dependencies
- Depends on Kbuild syntax and symbols defined by `Kconfig` and sourced child Kconfig files.
- Object names assume matching source files/subdirectories exist elsewhere in the tree.

## Integration Points
- Consumes `CONFIG_TYPEC` and controller symbols defined in `typec/Kconfig`.
- Recurses into `altmodes/`, `tcpm/`, `ucsi/`, `tipd/`, and `mux/` when selected.
- Produces `typec.o`, which aggregates Type-C class infrastructure.

## Risks
- Missing an `obj-*` line makes a configured driver invisible to the build.
- Incorrect composite membership can omit required Type-C core functions.
- Whitespace differences are mostly harmless, but object names must match module expectations from Kconfig help.

## Test/Build Signals
- Build signal is that selected Type-C configs produce expected objects/modules such as `typec.o`, `anx7411.o`, and subdirectory modules.
- `make drivers/usb/typec/` with selected configs should catch missing object names.
