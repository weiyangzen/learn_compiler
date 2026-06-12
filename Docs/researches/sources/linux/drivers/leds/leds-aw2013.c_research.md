# Research: sources/linux/drivers/leds/leds-aw2013.c

## Purpose
This I2C driver supports the Awinic AW2013 three-channel LED controller. It provides brightness and hardware blink for each channel and manages the chip regulators.

## Important APIs/Data Structures
`struct aw2013` stores a mutex, two regulators, I2C client, three `struct aw2013_led` entries, regmap, and enabled state. Each LED stores chip pointer, classdev, channel number, and max current setting. Register macros cover reset, global control, LED enable/config, PWM, and timing registers.

## Control Flow
Probe enables regulators, initializes regmap, verifies chip ID, parses firmware child nodes, and registers LEDs. `aw2013_chip_enable()` powers regulators and initializes common registers; `aw2013_chip_disable()` disables outputs and regulators when no LED is active. Brightness set enables the chip as needed, writes PWM, updates LED enable bits, and disables the chip when all LEDs are off. Blink set programs timing registers and mode bits, defaulting to 1 Hz when no delay is supplied.

## Dependencies
It depends on I2C, OF child nodes, regmap, regulator bulk APIs, mutex serialization, and the LED class.

## Integration Points
Firmware supplies LED channel ids, names, max current, and default triggers. LED sysfs and triggers use the brightness and blink callbacks to drive hardware PWM/timing.

## Risks
Power management is state-dependent; incorrect cached brightness can disable regulators while another LED should remain active. Blink timing is quantized to `AW2013_TIME_STEP`. Probe must unwind regulators on failures.

## Test/Build Signals
Build with regulator, I2C, regmap, and LED class support. Runtime validation includes chip ID, regulator sequencing, per-channel registration, brightness on/off transitions across multiple active LEDs, blink timing programming, and cleanup disabling hardware.
