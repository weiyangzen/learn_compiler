# Research: sources/linux/drivers/gpio/gpio-gpio-mm.c

## Purpose
ISA driver for Diamond Systems GPIO-MM and GPIO-MM-12 boards, exposing two Intel 8255-compatible PPIs as 48 GPIOs.

## Important APIs and Data Structures
The driver uses module parameter array `base[]` for ISA I/O base addresses. It configures an I/O-port regmap and passes `struct i8255_regmap_config` to `devm_i8255_regmap_register()`. `gpiomm_names` provides names for all 48 lines.

## Control Flow
For each configured ISA instance, `gpiomm_probe()` reserves the I/O port range, maps it with `devm_ioport_map()`, initializes an MMIO-style regmap with I/O-port access, fills i8255 config with two PPIs and line names, and registers the i8255 GPIO provider.

## Dependencies
Depends on ISA bus support, module parameters for hardware base addresses, regmap I/O-port support, and the local `gpio-i8255` helper namespace.

## Integration Points
Registered through `module_isa_driver(gpiomm_driver, num_gpiomm)`. Users must provide base addresses via the `base` module parameter; there is no firmware probing.

## Risks
Invalid or conflicting base addresses fail at region reservation. Actual GPIO behavior is delegated to the i8255 helper. The volatile register ranges must match the two PPI blocks at offsets 0 and 4.

## Test and Build Signals
Build requires ISA, regmap, and the I8255 helper. Runtime validation should include module-parameter enumeration, I/O region reservation, regmap initialization, 48 line names, and i8255 direction/value behavior.
