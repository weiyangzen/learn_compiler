# Research: sources/linux/drivers/leds/leds-pca955x.c

## Purpose
This file implements LED and optional GPIO support for PCA9550/9551/9552/9553 and IBM PCA9552 I2C LED driver chips. It controls LED selector registers plus two PWM/prescaler engines for full, off, dimmed, and blink modes.

## Important APIs/Data Structures
`struct pca955x_chipdef` captures chip width, slave-address mask, address-bit shift, and blink divider. `struct pca955x` stores the lock, LED array, chip definition, client, active blink bitmap, active pin bitmap, current blink period, and optional GPIO chip. `struct pca955x_led` stores per-output type, LED classdev, default state, and fwnode. Key functions include register access helpers, `pca955x_led_set()`, `pca955x_led_get()`, `pca955x_led_blink()`, optional GPIO callbacks, fwnode platform-data creation, and probe.

## Control Flow
Probe selects chip data from match data, optionally builds platform data from child fwnodes, validates the I2C address against the chip's address mask, checks SMBus support, allocates state, reads current LED selector registers, registers LED outputs, applies requested default states, preserves existing BLINK0 state when keeping hardware blink, writes changed selector registers, initializes PSC0/PSC1, and optionally registers a GPIO chip. Brightness writes update selector bits, using PWM1 for variable brightness. Blink uses PWM0 at 50 percent duty and enforces a single shared blink period across active blinking LEDs.

## Dependencies
The driver depends on I2C SMBus byte and block operations, LED class APIs, fwnode/OF parsing, DT binding constants for output type, optional GPIO chip support behind `CONFIG_LEDS_PCA955X_GPIO`, mutexes, and bit operations.

## Integration Points
It supports I2C IDs and OF compatibles for NXP and IBM variants. Child nodes map outputs through `reg` and optional `type`, with default-state handling. GPIO mode reserves pins through `active_pins`; LED registration also marks LED outputs active so GPIO users cannot claim them.

## Risks
The hardware has only one shared blink period for PWM0 and one shared PWM1 dimming level, so multiple LEDs can conflict or share brightness unexpectedly. `pca955x_led_get()` can return negative error codes cast as `enum led_brightness`. Address validation intentionally rejects mismatched chip/address combinations and may surprise board files with aliases. Optional GPIO support and LED support contend for the same output pins, making active-pin bookkeeping important.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_LEDS_PCA955X_GPIO`. Runtime signals include address validation logs, initial LED selector reads through auto-increment, LED class registration, PSC/PWM writes, `-EBUSY` for incompatible blink periods, and optional GPIO chip registration.
