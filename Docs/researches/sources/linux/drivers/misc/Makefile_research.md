# Research: sources/linux/drivers/misc/Makefile

## Purpose
This Makefile maps misc-driver Kconfig symbols to object files and subdirectories. For this subset, it connects the AD525x digital potentiometer core and bus glue options to their build products.

## Important APIs/Data Structures
- `obj-$(CONFIG_AD525X_DPOT) += ad525x_dpot.o` builds the shared digital potentiometer core.
- `obj-$(CONFIG_AD525X_DPOT_I2C) += ad525x_dpot-i2c.o` builds the I2C adapter driver.
- `obj-$(CONFIG_AD525X_DPOT_SPI) += ad525x_dpot-spi.o` builds the SPI adapter driver.
- Other `obj-*` lines route numerous misc drivers and subdirectories into Kbuild.
- `lan966x-pci-objs` demonstrates a composite object definition for that unrelated driver.

## Control Flow
There is no runtime control flow. Kbuild reads this file, substitutes each `CONFIG_*` tristate value, and compiles built-in or module objects accordingly. Subdirectories marked `obj-y` or `obj-$(CONFIG_...)` are descended into as part of the build graph.

## Dependencies
- Kernel Kbuild syntax and the configuration symbols defined by `drivers/misc/Kconfig` and other Kconfig files.
- The AD525x entries depend on source files `ad525x_dpot.c`, `ad525x_dpot-i2c.c`, and `ad525x_dpot-spi.c` existing in the same directory.

## Integration Points
- Directly consumes `CONFIG_AD525X_DPOT`, `CONFIG_AD525X_DPOT_I2C`, and `CONFIG_AD525X_DPOT_SPI`.
- The bus-specific AD525x objects depend at link/runtime level on symbols exported or compiled from the core object.
- The top-level kernel build reaches this file through the broader `drivers/` build hierarchy.

## Risks
- Enabling a bus glue object without the core would cause unresolved references to `ad_dpot_probe()` and `ad_dpot_remove()`, so the Makefile relies on Kconfig dependencies being correct.
- Object name changes must stay aligned with module names documented in Kconfig and with source file names.
- Because this Makefile controls many misc drivers, unrelated edits can unexpectedly alter broad kernel build output.

## Test/Build Signals
- With `CONFIG_AD525X_DPOT=m`, Kbuild should produce the core module object.
- With the I2C or SPI bus configs set, Kbuild should additionally compile `ad525x_dpot-i2c.o` or `ad525x_dpot-spi.o`.
- Link success confirms the bus glue can resolve shared AD525x core functions.
