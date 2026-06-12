# Research: sources/linux/drivers/leds/leds-expresswire.c

## Purpose
`leds-expresswire.c` is a shared helper library for Kinetic ExpressWire-style single-GPIO LED control protocols used by drivers such as KTD2692 and KTD2801.

## Important APIs/Data Structures
The file exports `expresswire_power_off()`, `expresswire_enable()`, and `expresswire_write_u8()` in the `EXPRESSWIRE` namespace. All functions operate on `struct expresswire_common_props`, which provides a control GPIO and protocol timing fields.

## Control Flow
Power-off drives the control GPIO low and sleeps for the configured poweroff time. Enable disables local IRQs, emits the detect pulse sequence with `udelay()`, then restores IRQs. Byte writes also disable local IRQs, emit a start pulse, send bits from MSB to LSB using short/long low/high pulse widths, emit an end sequence, and restore IRQs.

## Dependencies
It depends on GPIO consumer APIs, busy-wait timing, local IRQ save/restore, bit helpers, and the public `linux/leds-expresswire.h` interface.

## Integration Points
This is not a standalone LED class driver; it is a helper object built by `CONFIG_LEDS_EXPRESSWIRE` and exported for other LED drivers. Callers provide the GPIO and timing profile.

## Risks
The protocol relies on precise bit-banged timing and uses non-sleeping `gpiod_set_value()` while IRQs are disabled, so the GPIO must be suitable for atomic access. Incorrect timing values or GPIO type can corrupt command transmission.

## Test/Build Signals
Build signal: `CONFIG_LEDS_EXPRESSWIRE` maps to `leds-expresswire.o`. Validation should use a logic analyzer or GPIO trace to verify enable, power-off, and byte bit timing for both one and zero bits.
