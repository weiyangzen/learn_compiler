# Research: sources/linux/drivers/gpio/gpio-menz127.c

## Purpose
This MCB bus driver exposes MEN 16Z127, 16Z034, and 16Z037 GPIO controllers. It uses the generic MMIO GPIO helper for base GPIO operations and adds debounce and open-drain/push-pull configuration.

## Important APIs/Data Structures
`struct men_z127_gpio` embeds `struct gpio_generic_chip`, the mapped register base, and the requested MCB memory resource. Register constants cover control, pin state, direction, interrupt/debounce, and open-drain registers. `men_z127_set_config()` accepts `PIN_CONFIG_DRIVE_OPEN_DRAIN`, `PIN_CONFIG_DRIVE_PUSH_PULL`, and `PIN_CONFIG_INPUT_DEBOUNCE`.

## Control Flow
`men_z127_probe()` allocates state, requests and devm-registers release of MCB memory, maps it, chooses register width by MCB device ID, initializes `gpio_generic_chip` with data, set, and direction-output registers, overrides `.set_config`, and registers the chip. Debounce validation enforces 50 us minimum granularity and a 16-bit maximum, rounds to the hardware unit, toggles the global debounce-enable bit, and writes the per-GPIO debounce count. Open-drain configuration toggles the matching bit in `ODER`.

## Dependencies
The driver depends on MCB bus APIs, `gpio_generic_chip_init()`, MMIO accessors, pinconf configuration constants, and the `MCB` namespace import. It requires supported MCB IDs to infer the generic chip register size.

## Integration Points
The MCB ID table binds device IDs `0x7f`, `0x22`, and `0x25`. The generic GPIO helper supplies direction/value methods, while the driver supplies MEN-specific electrical and debounce configuration through gpiolib's `.set_config`.

## Risks
Debounce values outside the hardware range return `-EINVAL`; zero disables debounce despite the range macro rejecting zero for enabled values. The probe path returns `-EINVAL` for unknown IDs, so adding future compatible MEN devices requires updating size selection. All debounce and open-drain operations share the generic chip lock to avoid register RMW races.

## Test/Build Signals
Build with MCB, GPIO_GENERIC, and gpiolib support. Runtime signals include successful MCB memory request, `gpio_generic_chip_init()` success, GPIO registration, working direction/value operations, and pinconf tests for debounce rounding plus open-drain/push-pull toggling.
