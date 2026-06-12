# Research: sources/linux/drivers/gpio/gpio-104-idio-16.c

## Purpose
This driver supports the ACCES 104-IDIO-16 ISA board by adapting its register layout to the shared IDIO-16 regmap helper, exposing 16 industrial digital I/O lines and interrupt support.

## Important APIs/Data Structures
- `base[]` and `irq[]` module parameters enumerate ISA board instances.
- `idio_16_regmap_config` constrains writable, readable, and precious registers for the board.
- `idio_16_regmap_irqs[]` describes the board interrupt sources.
- `idio_16_regmap_config` from `gpio-idio-16.h` passes the regmap, IRQ line, and IRQ table to the common helper.

## Control Flow
`idio_16_probe()` reserves the ISA I/O range, maps it, initializes an I/O-port regmap, fills the shared IDIO-16 helper config, and calls `devm_idio_16_regmap_register()` to create the GPIO chip and interrupt support.

## Dependencies
The driver depends on ISA probing, regmap, the local `gpio-idio-16.h` helper, gpiolib, and IRQ support. It imports the `GPIO_IDIO_16` namespace.

## Integration Points
It is built under `CONFIG_GPIO_104_IDIO_16` and registered with `module_isa_driver_with_irq()`. Most behavior is delegated to the common IDIO-16 helper, so this file primarily supplies board-specific resources and register access policy.

## Risks
Because the common helper owns most GPIO behavior, errors in register range tables or IRQ metadata can manifest as incorrect line direction or interrupt behavior. ISA module parameters remain a runtime configuration risk.

## Test/Build Signals
Compilation verifies the helper namespace and regmap types. Runtime probe should claim the I/O ports, initialize the regmap, and register the IDIO-16 GPIO chip without IRQ setup errors.
