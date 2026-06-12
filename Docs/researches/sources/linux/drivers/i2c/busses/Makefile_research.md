# Research: sources/linux/drivers/i2c/busses/Makefile

## Purpose
This Makefile maps I2C hardware bus Kconfig symbols to bus-driver objects and grouped composite objects.

## Important APIs/Data Structures
For this work item, key mappings are `CONFIG_I2C_ALI1535 -> i2c-ali1535.o`, `I2C_ALI1563 -> i2c-ali1563.o`, `I2C_ALI15X3 -> i2c-ali15x3.o`, `I2C_AMD756 -> i2c-amd756.o`, `I2C_AMD8111 -> i2c-amd8111.o`, `I2C_ALTERA -> i2c-altera.o`, `I2C_AMD_MP2 -> i2c-amd-mp2-pci.o i2c-amd-mp2-plat.o`, `I2C_AMD_ASF -> i2c-amd-asf-plat.o`, `I2C_ASPEED -> i2c-aspeed.o`, and `I2C_ACORN -> i2c-acorn.o`.

## Control Flow
Kbuild includes bus-driver objects according to the selected `CONFIG_*` symbols. Composite drivers such as DesignWare, Octeon, ThunderX, AT91, and STM32F7 are assembled from multiple source files. AMD MP2 is built as two objects under one symbol, reflecting its PCI communication driver plus ACPI platform adapter driver.

## Dependencies
The dependencies are controlled in `busses/Kconfig`. This Makefile assumes those symbols already encode PCI, ACPI, OF, architecture, I/O port, and compile-test requirements.

## Integration Points
The top-level I2C Makefile descends into this directory unconditionally via `obj-y`. This file then selects the actual bus-driver objects that register `i2c_adapter` instances with the I2C core.

## Risks
Wrong object mappings create broken modules or missing driver coverage even when Kconfig is correct. Multi-object symbols such as `I2C_AMD_MP2` are especially sensitive because both halves need to be present for runtime probing.

## Test/Build Signals
Build each work-item symbol as built-in or module where supported. Confirm `CONFIG_I2C_DEBUG_BUS=y` applies `-DDEBUG` to bus drivers. For AMD MP2, verify both PCI and platform objects are built together.
