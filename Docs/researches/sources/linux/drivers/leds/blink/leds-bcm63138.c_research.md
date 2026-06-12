# Research: sources/linux/drivers/leds/blink/leds-bcm63138.c

## Purpose
This platform driver controls the Broadcom BCM63138-family MMIO LED controller. It exposes each child-node LED through the LED class, supports brightness levels up to 9, and maps selected equal-duty blink periods to hardware flash-rate encodings.

## Important APIs/Data Structures
- `struct bcm63138_leds` holds the device, MMIO base, and spinlock.
- `struct bcm63138_led` holds per-LED class device state, pin number, and polarity.
- Register helpers `bcm63138_leds_read`, `bcm63138_leds_write`, and `bcm63138_leds_update_bits` perform MMIO access.
- LED callbacks are `bcm63138_leds_brightness_set` and `bcm63138_leds_blink_set`.
- Probe registers LEDs through `devm_led_classdev_register_ext`.

## Control Flow
`bcm63138_leds_probe` allocates controller state, maps the MMIO resource, initializes the spinlock, optionally programs `brcm,serial-shift-bits`, disables hardware LED mode, clears serial/parallel polarity, and iterates available child nodes. `bcm63138_leds_create_led` validates each child `reg` pin, reads `active-low`, registers the LED class device, optionally selects pinctrl, programs polarity, disables hardware ownership for the pin, clears blink, and applies initial brightness. Runtime brightness writes update `SW_DATA`, brightness nibbles, and flash-rate nibbles under the spinlock. Blink rejects unequal on/off delays and accepts only supported approximate periods.

## Dependencies
The driver depends on platform devices, OF child nodes, MMIO access, pinctrl, spinlocks, and the LED class. Kconfig requires `LEDS_CLASS`, `HAS_IOMEM`, and `OF`.

## Integration Points
The OF match string is `brcm,bcm63138-leds`. Child nodes use `reg` for the LED pin and may use `active-low`; the parent may use `brcm,serial-shift-bits`. The driver integrates with the LED subsystem through `led_classdev` brightness and blink callbacks.

## Risks
`brcm,serial-shift-bits` is written through `GENMASK(shift_bits - 1, 0)`, so invalid zero or excessive values would be risky if not constrained by bindings. Only equal on/off blink delays are supported, and unsupported periods return `-EINVAL`. Per-child allocation failures or registration failures are logged but do not fail the entire probe.

## Test/Build Signals
Compile coverage comes from `CONFIG_LEDS_BCM63138`. Runtime signals include successful probe on `brcm,bcm63138-leds`, LED sysfs nodes for valid child `reg` entries, brightness updates changing `SW_DATA`/brightness registers, and blink requests accepting only the documented 65 ms to 1280 ms equal-delay bands.
