# Research: sources/linux/drivers/leds/leds-lp3944.c

## Purpose
`leds-lp3944.c` drives the LP3944 Funlight I2C LED controller, supporting up to eight LEDs with on/off and shared hardware blink via DIM modes.

## Important APIs/Data Structures
`struct lp3944_data` owns a mutex, I2C client, and fixed array of `struct lp3944_led_data`. Each LED records ID, type, class device, and client. Platform data defines which outputs are LEDs, inverted LEDs, or unused.

## Control Flow
Probe requires platform data and SMBus byte-data support, allocates state, initializes the mutex, and configures LED class devices from the platform LED table. Brightness maps to `lp3944_led_set()` with boolean status. Blink validates total period, defaults zero/zero to 500/500 ms, computes duty cycle, adjusts for inverted LEDs, programs DIM0 period/duty registers, and assigns the LED to DIM0. Register writes update two-bit LED status fields in LS0/LS1 under the mutex.

## Dependencies
The driver depends on I2C SMBus byte access, LP3944 platform data, LED class APIs, and mutex serialization for read/modify/write selector registers.

## Integration Points
It binds to I2C ID `lp3944`. The object is built from `CONFIG_LEDS_LP3944`. LED names and default statuses come from platform data.

## Risks
All hardware blink users share DIM0, so multiple LEDs cannot have independent hardware blink patterns. Inverted LEDs only invert direct on/off status, not DIM selector values. The driver is platform-data only and manually unregisters LEDs on remove/error.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP3944` maps to `leds-lp3944.o`. Tests should cover normal and inverted LED status, LS0/LS1 bitfield updates, blink period/duty calculations, shared DIM behavior, and error unwind.
