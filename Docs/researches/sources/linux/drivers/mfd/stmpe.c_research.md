# Research: sources/linux/drivers/mfd/stmpe.c

## Purpose

This file is the common STMPE MFD core. It abstracts I2C/SPI register access, defines variant capabilities, manages regulators, resets and initializes chips, implements nested IRQ handling, exports register/block/function helpers, and creates GPIO, keypad, touchscreen, ADC, and PWM child devices.

## Important APIs/Data Structures

- `struct stmpe_platform_data` stores parsed child block requests, IRQ trigger, autosleep settings, and device ID.
- Exported helpers include `stmpe_enable()`, `stmpe_disable()`, `stmpe_reg_read()`, `stmpe_reg_write()`, `stmpe_set_bits()`, `stmpe_block_read()`, `stmpe_block_write()`, `stmpe_set_altfunc()`, `stmpe811_adc_common_init()`, `stmpe_probe()`, and `stmpe_remove()`.
- Variant data is represented by `struct stmpe_variant_info` and `struct stmpe_variant_block`.
- Variant tables cover STMPE610, 801, 811, 1600, 1601, 1801, 2401, and 2403, plus no-IRQ STMPE801.
- `stmpe_irq_chip` and `stmpe_irq_ops` implement nested interrupt masking and mapping.

## Control Flow

Transport drivers call `stmpe_probe()` with a filled `struct stmpe_client_info` and part number. The core allocates platform data from DT children, reads optional ADC and autosleep properties, allocates state, enables optional VCC/VIO regulators, runs transport init, resolves IRQ source from an IRQ GPIO or transport IRQ, switches to no-IRQ variant data when supported, initializes the chip, creates an IRQ domain and threaded IRQ if present, then registers requested child devices.

Chip initialization reads and validates the chip ID, disables all modules, resets the chip, programs interrupt control based on trigger type, optionally enables autosleep, and writes the interrupt-control register. IRQ handling reads status banks, filters by cached enable registers, dispatches nested IRQs, and clears handled status bits. Remove tears down the IRQ domain, disables regulators, disables ADC, and removes children.

## Dependencies

The file depends on transport callbacks from `stmpe-i2c.c` or `stmpe-spi.c`, MFD core, IRQ domains, GPIO descriptors, regulators, OF parsing, PM wake helpers, and STMPE public definitions from `<linux/mfd/stmpe.h>`.

## Integration Points

Child drivers use exported register, block, function-enable, alternate-function, and STMPE811 ADC helper APIs. Transport drivers provide the bus-specific callbacks and reuse exported PM ops. DT child compatible strings select which MFD cells are instantiated.

## Risks

The core assumes `stmpe_variant_info[partnum]` is valid; a bad part number would dereference NULL. Some variant enable routines silently ignore unsupported block bits or build masks in a way that depends on caller filtering. IRQ enable state is cached in `ier[]` and synchronized later, so failed register writes can desynchronize software and hardware masks. No-IRQ mode is supported only for STMPE801. Regulator-enable failures are warnings, so probe can continue without supplies actually enabled.

## Test/Build Signals

Build should cover both I2C and SPI transports and all child block configs. Runtime signals include chip ID validation for each variant, successful reset completion, correct child creation from DT children, nested IRQ dispatch and masking, autosleep programming on supported variants, alternate-function setup, regulator cleanup, and suspend/resume wake IRQ behavior.
