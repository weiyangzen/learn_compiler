# Research: sources/linux/drivers/dpll/zl3073x/Makefile

## Purpose
This Makefile defines how the ZL3073x driver family is assembled into kernel objects.

## Important APIs/Data Structures
The main object groups are `zl3073x.o` built from `chan.o core.o devlink.o dpll.o flash.o fw.o out.o prop.o ref.o synth.o`, plus separate `zl3073x_i2c.o` from `i2c.o` and `zl3073x_spi.o` from `spi.o`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_...)` lines. When `CONFIG_ZL3073X` is enabled, the core multi-object driver is linked. When transport-specific config options are enabled, small wrapper modules for I2C and/or SPI are linked against the exported core symbols.

## Dependencies
This file depends on `Kconfig` symbol selection and on symbol exports from `core.c` such as `zl3073x_regmap_config`, `zl3073x_devm_alloc()`, and `zl3073x_dev_probe()`.

## Integration Points
The split between core and transport modules is intentional: the bus wrappers import the `"ZL3073X"` namespace and delegate all meaningful initialization into the shared core object graph.

## Risks
The biggest risk is object list drift: if a new source file is added to the directory but not listed here, it silently disappears from builds. The converse risk is unresolved references if object membership does not match exported symbol boundaries.

## Test/Build Signals
Kbuild link success for the three targets is the strongest signal. Module composition also indicates architectural intent: transport modules should stay thin and link cleanly against the shared core.
