# Research: sources/linux/drivers/leds/flash/leds-sy7802.c

## Purpose
This file implements the Silergy SY7802 I2C flash LED controller. It exposes each firmware child LED as a `led_classdev_flash`, supporting torch brightness, flash current, flash strobe, timeout, and fault reporting through the LED flash class.

## Important APIs/Data Structures
`struct sy7802` owns the device, `regmap`, mutex, enable GPIO, VIN regulator, strobe bitmask, and flexible array of `struct sy7802_led`. `struct sy7802_led` wraps `struct led_classdev_flash` plus chip and LED id. The exported-facing behavior is in `sy7802_flash_ops`, while `sy7802_regmap_config` defines 8-bit register access and reset defaults.

## Control Flow
`sy7802_probe()` validates that one or two LED child nodes exist, allocates state, requests the enable GPIO and VIN regulator, initializes regmap, enables the chip, checks `SY7802_REG_DEV_ID`, parses child nodes, and registers flash class devices. Torch writes temporarily force the mode off, update current bits, then restore enable state. Strobe state updates a shared `fled_strobe_used` mask so multi-LED flash activation uses common enable bits.

## Dependencies
The driver depends on I2C, regmap, GPIO descriptors, regulators, OF child nodes, and `linux/led-class-flash.h`.

## Integration Points
Firmware provides LED child nodes, names, source ids, `led-max-microamp`, `flash-max-microamp`, and timeout properties. Runtime integration is via `/sys/class/leds/*` flash attributes and the LED core registration path.

## Risks
Fault reads clear chip status, so polling can consume diagnostics. Torch and flash share global mode bits, making mutex coverage and `fled_strobe_used` consistency important. Current conversion assumes validated property ranges and fixed hardware steps.

## Test/Build Signals
Build coverage comes from enabling the SY7802 flash LED driver with I2C, regmap, regulator, GPIO, and LED flash class support. Runtime signals are successful probe, correct sysfs flash attribute creation, valid chip ID detection, torch/flash mutual exclusion, and expected fault bits after hardware fault injection.
