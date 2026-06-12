# Research: sources/linux/drivers/gpio/gpio-loongson1.c

## Purpose
This platform driver supports Loongson 1 SoC GPIO controllers. It uses the generic MMIO GPIO helper for value and direction operations, with custom request/free hooks to enable or disable GPIO function bits.

## Important APIs/Data Structures
`struct ls1x_gpio_chip` wraps a `gpio_generic_chip` and MMIO base. Register constants define GPIO configuration, direction, data, and output registers. Key functions are `ls1x_gpio_request`, `ls1x_gpio_free`, and `ls1x_gpio_probe`.

## Control Flow
Probe maps resource 0, initializes generic GPIO callbacks using data/output/direction registers, installs request/free hooks, clears `ngpio` so gpiolib reads line count from firmware, registers the gpiochip, and logs the resulting pin count. Request sets the corresponding bit in `GPIO_CFG`; free clears it.

## Dependencies
It depends on platform MMIO resources, OF matching, generic GPIO helpers, raw MMIO access, and gpiolib.

## Integration Points
The OF compatible is `loongson,ls1x-gpio`. Firmware supplies the GPIO count through standard gpiolib properties because the driver leaves `ngpio` as zero before registration.

## Risks
Request/free modify the function-select register under the generic GPIO lock, but correctness depends on one bit per line semantics. Probe error handling logs a generic failure after generic init or registration errors. Incorrect firmware `ngpios` will directly affect exported line count.

## Test/Build Signals
Build signals are platform driver and OF match registration. Runtime validation should cover function enable/disable on request/free, generic value/direction operations, firmware-derived line count, and proper failure on MMIO mapping or gpiochip registration errors.
