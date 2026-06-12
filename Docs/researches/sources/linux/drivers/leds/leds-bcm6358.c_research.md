# Research: sources/linux/drivers/leds/leds-bcm6358.c

## Purpose
This platform driver controls Broadcom BCM6358 serial LED outputs. It exposes each firmware-described serial LED as a binary LED class device.

## Important APIs/Data Structures
`struct bcm6358_led` embeds `led_classdev`, MMIO base, pin number, and active-low flag. Helpers `bcm6358_led_read()`, `bcm6358_led_write()`, and `bcm6358_led_busy()` wrap the controller registers and busy polling.

## Control Flow
Probe maps the MMIO resource, configures serial LED clock divisor and polarity from DT, then iterates child LED nodes. `bcm6358_led()` validates each `reg` index, reads default-state, writes the initial output, sets `brightness_set`, and registers the LED. Brightness set waits for the controller to become idle, updates the bit corresponding to the LED, and writes the new value.

## Dependencies
It depends on platform devices, OF child nodes, MMIO accessors, delay/polling helpers, spinlock protection, and the LED class.

## Integration Points
Device tree properties configure controller clock/polarity and child LED names/default states. The LED core invokes the brightness callback for sysfs and trigger output.

## Risks
Busy waiting has a fixed retry count, so a stuck controller can drop updates. Active-low inversion and serial shift ordering must match board wiring. Shared register updates require locking to avoid losing concurrent LED changes.

## Test/Build Signals
Build with OF/platform/MMIO/LED support. Runtime validation should cover probe with valid and invalid child indices, initial `default-state`, brightness changes under active-low and active-high wiring, busy-timeout diagnostics, and no register corruption with multiple LEDs.
