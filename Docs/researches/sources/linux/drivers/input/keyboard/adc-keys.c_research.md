# Research: sources/linux/drivers/input/keyboard/adc-keys.c

## Purpose
This file implements a platform input driver for buttons connected through an ADC resistor ladder. It periodically reads an IIO voltage channel, maps the closest configured threshold to a keycode, and reports key press/release events.

## Important APIs and Data Structures
- `struct adc_keys_button` stores one threshold voltage and keycode.
- `struct adc_keys_state` stores the IIO channel, key count, last reported key, key-up threshold, and keymap.
- `adc_keys_load_keymap()` parses child firmware nodes containing `press-threshold-microvolt` and `linux,code`.
- `adc_keys_poll()` reads the ADC through `iio_read_channel_processed()`, finds the closest key threshold, compares against the key-up voltage, and reports transitions.
- `adc_keys_probe()` wires firmware properties, input polling, optional autorepeat, and input registration.

## Control Flow
Probe obtains the `buttons` IIO channel, verifies it is voltage typed, reads the key-up threshold, loads child-node key mappings, allocates an input device, sets key bits, configures polling through `input_setup_polling()`, optionally sets `poll-interval`, and registers the device. Each poll reads the ADC; read failures force a key release by substituting the key-up voltage. The driver releases the previous key if it changed, reports the new key if any, syncs, and updates `last_key`.

## Dependencies
The driver depends on platform devices, firmware properties, OF matching, IIO consumer APIs, input polling support, and devm-managed allocation/input helpers. Kconfig requires `IIO`.

## Integration Points
It binds firmware nodes compatible with `adc-keys`. Board or device-tree data supplies the IIO channel named `buttons`, `keyup-threshold-microvolt`, child key thresholds, keycodes, optional `autorepeat`, and optional `poll-interval`.

## Risks
Threshold matching is nearest-neighbor and assumes the key-up threshold is farther from pressed-key voltages than the selected key threshold. Ambiguous resistor values can cause wrong key reports. Only one key can be active at a time. ADC read failures release all keys, which is safe but may hide transient hardware problems. Firmware voltage values are divided by 1000, so units must be correct.

## Test and Build Signals
Build requires `CONFIG_KEYBOARD_ADC` and IIO. Runtime testing can use an IIO test channel or hardware ladder to verify threshold selection, key release, autorepeat, poll interval, missing-property failures, and read-error release behavior.
