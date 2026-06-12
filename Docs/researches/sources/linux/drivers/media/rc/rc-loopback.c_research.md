# Research: sources/linux/drivers/media/rc/rc-loopback.c

## Purpose
This module creates a virtual rc-core raw IR device that loops transmitted raw IR back into the receive path. It is intended for rc-core debugging and scripted tests without physical IR hardware.

## Important APIs/data structures
`struct loopback_dev` stores the virtual device, transmit mask/carrier/duty settings, idle state, wideband mode, carrier reporting state, and accepted receive carrier range. The registered `rc_dev` is `RC_DRIVER_IR_RAW` with both receive and transmit callbacks. It exposes setters for TX mask, carrier, duty cycle, RX carrier range, idle state, wideband receiver, carrier reporting, wakeup filter, and raw transmit.

## Control flow
`loop_init` allocates and configures an rc-core device with all raw decoders allowed and all raw encoders allowed for wakeup. `loop_tx_ir` checks whether the configured TX carrier is in the accepted RX range and whether the TX mask matches the active receiver type. If accepted, it converts the transmit buffer into alternating `struct ir_raw_event` entries, optionally injects an overflow for very long pulses, optionally emits a carrier report, appends a timeout-sized trailing space, and wakes raw decoding.

`loop_set_wakeup_filter` encodes a scancode for the selected wakeup protocol with `ir_raw_encode_scancode` and feeds the raw result back into the same device.

## Dependencies
The module depends on rc-core allocation, registration, raw event storage, raw scancode encoding, and protocol bit masks. It uses no platform, USB, or PNP hardware interface.

## Integration points
This is a direct rc-core integration test point. Users can exercise sysfs protocol changes, LIRC raw receive, TX APIs, wakeup filter encoding, carrier reports, and timeout behavior through one virtual device.

## Risks
The device state is a single static global, so only one loopback instance exists. `loop_set_tx_mask` returns `2` for an invalid mask rather than a conventional negative errno, which callers may not expect. It simulates hardware behavior only approximately; passing loopback tests does not guarantee timing accuracy on physical devices.

## Test/build signals
The module uses `module_init` and `module_exit`. Build and runtime signals include successful `rc_register_device`, creation of the virtual rc device, TX loopback decoding through enabled protocols, carrier range filtering, wakeup filter loopback, and cleanup through `rc_unregister_device` plus `rc_free_device`.
