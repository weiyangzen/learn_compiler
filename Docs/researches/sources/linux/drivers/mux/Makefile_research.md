# Research: sources/linux/drivers/mux/Makefile

## Purpose
This Makefile maps mux Kconfig symbols to the generic mux core and the concrete mux controller modules.

## Important APIs/Data Structures
- `mux-core-objs := core.o` builds the generic framework module.
- Per-driver object aliases map module names such as `mux-adg792a` and `mux-mmio` to one C source each.
- `obj-$(CONFIG_...)` lines decide which modules or built-in objects participate in the kernel build.

## Control Flow
There is no runtime control flow. Kbuild expands enabled config symbols into object inclusion, compiling `core.o` under `CONFIG_MULTIPLEXER` and driver objects under their matching mux driver symbols.

## Dependencies
The Makefile depends on symbols declared in `sources/linux/drivers/mux/Kconfig`. It also relies on Kbuild conventions for composite object names and module generation.

## Integration Points
The listed objects implement the provider side of `<linux/mux/driver.h>`. The module names documented in Kconfig correspond to the composite object prefixes defined here.

## Risks
If `CONFIG_MULTIPLEXER` is enabled without the intended core API surface, consumers of exported mux symbols would fail at link time. Renaming an object prefix would also change the module name and break Kconfig help text or module autoload expectations.

## Test/Build Signals
Signals are compile/link results for combinations of `CONFIG_MULTIPLEXER`, `CONFIG_MUX_ADG792A`, `CONFIG_MUX_ADGS1408`, `CONFIG_MUX_GPIO`, and `CONFIG_MUX_MMIO`. Module builds should produce the names advertised by Kconfig.
