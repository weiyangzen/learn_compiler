# Research: sources/linux/drivers/leds/leds-pca9532.c

## Purpose
This file implements LED, optional GPIO, and optional beeper support for PCA9530/9531/9532/9533 I2C LED dimmers. It maps LED brightness and blink requests to LED selector, PWM, and prescaler registers.

## Important APIs/Data Structures
`struct pca9532_data` stores the I2C client, up to 16 `pca9532_led` entries, update mutex, optional input device/work item, optional GPIO chip, chip info, PWM/PSC state, and a hardware-blink flag. `pca9532_chip_info_tbl` defines LED counts for each chip. Key functions include `pca9532_set_brightness()`, `pca9532_set_blink()`, `pca9532_setled()`, `pca9532_setpwm()`, optional GPIO callbacks, input beeper callbacks, and `pca9532_configure()`.

## Control Flow
Probe obtains platform data or builds it from DT, checks SMBus byte-data support, allocates state, sets client data, initializes the mutex, and calls `pca9532_configure()`. Configuration writes initial PWM/PSC registers, walks every output definition, registers LED devices, reserves PWM1 for the N2100 beeper when requested, and optionally registers a GPIO chip for GPIO outputs. Brightness maps off/full to selector states and intermediate values to PWM0. Hardware blink uses PWM1 if available and rejects conflicts with other PWM1 users at a different period.

## Dependencies
The driver depends on I2C SMBus byte-data operations, LED class APIs, optional input subsystem support for the beeper, optional GPIO chip support behind `CONFIG_LEDS_PCA9532_GPIO`, OF parsing, platform data from `linux/leds-pca9532.h`, workqueues, and a mutex.

## Integration Points
The driver supports both I2C ID and OF compatible matching. DT children provide labels, type, default trigger, and default state; top-level properties can initialize `nxp,pwm` and `nxp,psc`. User space sees LED devices, optional GPIO lines, and optional input sound device for beeper use.

## Risks
Intermediate LED brightness shares PWM0 across all dimmed LEDs and averages requested brightness, so one LED can affect others. Hardware blink shares PWM1 and therefore supports only one blink timing unless all blinking LEDs use the same delays. When the beeper reserves PWM1, hardware blink is disabled. Some I2C operations ignore errors in helper paths, especially register writes in `pca9532_setpwm()` and `pca9532_setled()`.

## Test/Build Signals
Build signals include I2C, LED, optional GPIO, and optional input support. Runtime signals include valid SMBus functionality, correct LED count per compatible, class LED registration, blink fallback errors when PWM1 is unavailable or conflicting, optional GPIO chip registration, and workqueue-driven beeper PWM updates.
