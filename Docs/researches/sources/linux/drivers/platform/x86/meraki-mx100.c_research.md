# Research: sources/linux/drivers/platform/x86/meraki-mx100.c

## Purpose
This board platform driver describes Cisco Meraki MX100 GPIO LEDs and reset button using software nodes, then creates standard `leds-gpio` and `gpio-keys-polled` platform devices.

## Important APIs/Data Structures
The file defines a `gpio_ich` software node, child software nodes for each LED and the reset key, property arrays for labels, triggers, GPIO lines, debounce, and key code, and platform-device pointers for cleanup.

## Control Flow
Module init checks DMI vendor/product for Cisco MX100, forces GPIO60 into GPIO mode by writing I/O port `0x530`, registers the software-node group, creates the LED platform device, then creates the polled key platform device. Exit unregisters devices and software nodes.

## Dependencies
It depends on DMI, software nodes/properties, platform devices, GPIO property bindings, input event codes, LED GPIO and gpio-keys-polled consumers, and raw I/O port access.

## Integration Points
The software nodes are consumed by generic `leds-gpio` and `gpio-keys-polled` drivers. The reset key reports `KEY_RESTART`; LEDs use labels such as `mx100:green:internet` and GPIO offsets on `gpio_ich`.

## Risks
The direct `outl(inl(0x530) | BIT(28), 0x530)` board setup is chipset-specific. Failure to register the second platform device correctly unwinds the LED device and software nodes. GPIO polarity and offsets are fixed to this board.

## Test/Build Signals
Build signals include software-node and platform-device APIs. Runtime tests should verify DMI gating, GPIO60 mode write, LED device creation, reset key polling, and cleanup on module unload.
