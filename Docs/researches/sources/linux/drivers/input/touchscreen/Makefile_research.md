# Research: sources/linux/drivers/input/touchscreen/Makefile

## Purpose

This Makefile maps touchscreen Kconfig symbols to driver objects and defines composite object groupings for touchscreen drivers with shared core files.

## Important APIs/Data Structures

The file uses Kbuild variables such as `obj-$(CONFIG_TOUCHSCREEN_...) += ...`. Composite object definitions include `wm97xx-ts-y := wm97xx-core.o`, `goodix_ts-y := goodix.o goodix_fwupload.o`, and `tsc2007-y := tsc2007_core.o` with optional `tsc2007-$(CONFIG_TOUCHSCREEN_TSC2007_IIO) += tsc2007_iio.o`.

The specific work-item driver mapping is `obj-$(CONFIG_TOUCHSCREEN_88PM860X) += 88pm860x-ts.o`.

## Control Flow

There is no runtime control flow. Kbuild evaluates config symbols and compiles the corresponding objects as built-in or modules. Composite objects group multiple `.o` files into one module or built-in unit.

## Dependencies

The file depends on the touchscreen Kconfig symbols and on the existence of every listed source file. Some symbols map to one object; others map to grouped objects whose subobject inclusion depends on additional config symbols.

## Integration Points

This Makefile is included by the parent input subsystem build. It integrates Kconfig choices with source files such as `88pm860x-ts.c`, serial touchscreen drivers that depend on serio, USB composite touchscreen support, PMIC drivers, and I2C/SPI controller drivers.

## Risks

The large mapping table can drift when drivers are renamed, split, or removed. Composite object names must match module-name expectations in Kconfig help. Optional subobjects, such as the TSC2007 IIO support, must be guarded correctly to avoid unresolved symbols or missing functionality.

## Test/Build Signals

Build validation should enable each relevant `CONFIG_TOUCHSCREEN_*` symbol and confirm the expected object is compiled. For this work item, enabling `CONFIG_TOUCHSCREEN_88PM860X` should build `88pm860x-ts.o`; enabling composite options should produce grouped modules such as `goodix_ts` and `wm97xx-ts` with their configured subobjects.
