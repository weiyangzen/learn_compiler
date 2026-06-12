# Research: sources/linux/include/media/rc-core.h

## Purpose
Defines the remote-controller core device model, raw IR event model, registration/reporting APIs, and key/scancode helpers.

## Important APIs/Data Structures
- enum rc_driver_type distinguishes scancode, raw IR RX, and raw IR TX drivers.
- struct rc_scancode_filter and enum rc_filter_type model normal/wakeup filters.
- struct lirc_fh tracks open lirc file state and FIFOs.
- struct rc_dev stores device identity, keymap, protocol masks, input device, raw/lirc state, key timers, filters, private data, and hardware callbacks.
- rc_allocate/free/register/unregister and devm variants manage RC devices.
- rc_keydown(), rc_keydown_notimeout(), rc_repeat(), rc_keyup(), and rc_g_keycode_from_table() report input events.
- struct ir_raw_event plus ir_raw_event_store/handle/filter/timeout and encode helpers handle pulse/space data.
- ir_extract_bits() and ir_nec_bytes_to_scancode() provide protocol helpers.

## Control Flow
Hardware drivers allocate rc_dev, fill identity/protocol/callback fields, register it, then report decoded scancodes or raw IR events. rc-core translates scancodes through rc-map into input events and manages repeats/key-up timers; raw IR events are queued to decoders or lirc consumers.

## Dependencies
- linux spinlock/cdev/kfifo/time/timer
- media/rc-map.h
- CONFIG_LIRC gates lirc-specific fields.

## Integration Points
- Connects media IR receivers/transmitters to Linux input and optional lirc character devices.
- Used by ir-kbd-i2c.h and many USB/PCI media devices.

## Risks
- Protocol masks must match hardware decode/encode capability or userspace can select unsupported protocols.
- Timer/repeat state is protected by keylock and must be updated through rc-core helpers.
- Raw event duration limits and timeout handling affect decoder reliability.
- NEC helper selects NEC/NECX/NEC32 based on complement-byte validation.

## Test/Build Signals
Build RC drivers and test registration, keymap lookup, protocol changes, repeat/key-up timing, raw pulse decoding, lirc read/write where enabled, wakeup filters, and TX carrier/duty callbacks.
