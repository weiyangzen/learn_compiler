# Research: sources/linux/drivers/gpio/gpio-xtensa.c

## Purpose

This file exposes Xtensa LX4 processor external wire state through gpiolib. It registers two fixed 32-line gpio chips: one read-only input chip for `impwire` and one output-capable chip for `expstate`. Hardware access is via Xtensa special instructions and coprocessor enable handling rather than MMIO.

## Important APIs/Data Structures

The file defines two `struct gpio_chip` instances, `impwire_chip` and `expstate_chip`. Coprocessor helpers `enable_cp` and `disable_cp` save interrupt state and CPENABLE where needed. GPIO callbacks include `xtensa_impwire_get_direction`, `xtensa_impwire_get_value`, `xtensa_expstate_get_direction`, `xtensa_expstate_get_value`, and `xtensa_expstate_set_value`.

## Control Flow

Module init registers a platform driver. Probe registers the read-only `impwire` chip and then the `expstate` chip. Input reads execute `read_impwire`; expstate reads execute `rur.expstate`; expstate writes use `wur.expstate`. On configurations where the Xtensa IO processor is a coprocessor, the driver temporarily enables it with local IRQs disabled around special-register access.

## Dependencies

The driver depends on Xtensa architecture support, `asm/coprocessor.h`, inline assembly for impwire/expstate access, gpiolib, platform device registration, and local IRQ save/restore primitives.

## Integration Points

It binds a platform driver named `"xtensa-gpio"`. The integration surface is two gpio chips registered directly from probe. There is no firmware match table in this file; platform instantiation is expected from Xtensa platform code.

## Risks

The implementation is architecture-specific and depends on exact special instruction availability. The comment notes SMP concerns: different cores may have different IO wires, so a theoretical SMP-aware version would need more careful CPU affinity handling. Expstate is treated as entirely output and impwire as entirely input, with no direction changes.

## Test/Build Signals

Build signals include `module_init` through `xtensa_gpio_init`, platform driver registration, `MODULE_DESCRIPTION("Xtensa LX4 GPIO32 driver")`, and `MODULE_LICENSE("GPL")`. Runtime checks should verify both 32-line chips register, impwire reads are stable, expstate writes can be read back, and coprocessor enable/restore paths preserve interrupt and CPENABLE state.
