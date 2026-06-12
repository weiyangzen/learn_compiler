# Research: sources/linux/drivers/input/keyboard/tm2-touchkey.c

## Purpose

This file implements the Samsung TM2/Midas/Aries/TC360 I2C touchkey driver. It powers the touchkey controller, reports capacitive button events, and exposes the touchkey backlight through the LED class.

## Important APIs/Data Structures

- `struct touchkey_variant` describes register layout, LED commands, no-register protocol mode, and fixed-regulator behavior.
- `struct tm2_touchkey_data` stores client, input device, LED class device, regulators, selected variant, keycodes, and key count.
- `tm2_touchkey_led_brightness_set()` sends LED on/off commands and optionally adjusts regulator voltage.
- `tm2_touchkey_irq_handler()` reads the key status byte, decodes index and press/release bit, reports keys, and syncs LED state for fixed-regulator variants.
- `tm2_touchkey_power_enable()` and `tm2_touchkey_power_disable()` manage the bulk regulators.

## Control Flow

Probe checks SMBus byte and byte-data support, allocates state, selects variant from OF data, obtains three regulators, reads `linux,keycodes` or defaults to phone/back keys, powers the device and installs a devm cleanup action, allocates/configures/registers input, requests a threaded IRQ, registers an LED class device, and initializes fixed-regulator LED state. The IRQ handler reads either a raw byte or a register byte, validates the key index, emits scan code and key state events, releases all keys on release events, and keeps the LED command synchronized for hardware that turns backlight on during touch. Suspend disables IRQ and powers off regulators; resume enables IRQ and powers the device back up.

## Dependencies

The driver depends on I2C SMBus, OF match data, regulator bulk APIs, LED class, threaded IRQs, PM sleep hooks, and input core.

## Integration Points

It binds to `cypress,tm2-touchkey`, `cypress,midas-touchkey`, `cypress,aries-touchkey`, and `coreriver,tc360-touchkey`. Firmware may provide `linux,keycodes`; userspace sees input events and an LED named `tm2-touchkey`.

## Risks

The press/release bit semantics are variant-specific and easy to invert. Suspend currently disables IRQ before powering down, while resume enables IRQ before power-up completes. Fixed-regulator variants have a side effect where touching hardware can alter LED state, requiring explicit resynchronization.

## Test/Build Signals

Signals include regulator acquisition/enabling, default or DT keycode registration, IRQ status byte decoding, LED class registration, LED on/off I2C commands, and successful suspend/resume power cycling.
