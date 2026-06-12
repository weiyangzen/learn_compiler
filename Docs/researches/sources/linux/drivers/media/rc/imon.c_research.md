# Research: sources/linux/drivers/media/rc/imon.c

## Purpose
This is the main SoundGraph iMON USB driver for combined IR receivers, front-panel controls, LCD/VFD displays, optional RF pairing, and some touchscreen variants. It registers rc-core and input devices, exposes display character devices/sysfs attributes, and handles one- or two-interface USB devices.

## Important APIs/Data Structures
`struct imon_context` is the central state object: USB devices/endpoints/URBs, display flags, tx state, rc/input/touch devices, key state, protocol mode, display type, device descriptor, refcount, and disconnect/RCU lifetime fields. Important functions include `imon_probe()`, `imon_disconnect()`, `imon_init_intf0()`, `imon_init_intf1()`, `imon_init_rdev()`, `imon_init_idev()`, `imon_incoming_packet()`, `imon_ir_change_protocol()`, `send_packet()`, `vfd_write()`, and `lcd_write()`.

## Control Flow
Probe creates or attaches to an `imon_context` depending on interface number. Interface 0 allocates URBs, locates endpoints, submits receive URB, registers panel/mouse input and rc-core scancode device, and optionally registers display sysfs/USB minor devices. Interface 1 shares the context and may register touchscreen input. RX callbacks resubmit URBs and route packets through `imon_incoming_packet()`, which classifies panel, iMON, or MCE data, handles mouse/touch/pad translation, and emits rc-core or input events. Display writes and protocol changes use `send_packet()` to serialize USB TX and wait for completion.

## Dependencies
It depends on USB core, input subsystem, rc-core scancode APIs, sysfs, timers, mutexes, spinlocks, completions, RCU, and device-specific USB ID descriptor tables embedded in the file.

## Integration Points
rc-core integration is through `RC_DRIVER_SCANCODE`, `change_protocol`, `rc_keydown()`, `rc_keyup()`, and keymap lookups. Input integration handles panel keys, knob/mouse relative events, and touchscreen absolute events. USB class-driver integration exposes `/dev/lcd*` or `/dev/vfd*` for displays.

## Risks
This file has significant lifetime and concurrency risk: two USB interfaces share one context, display file descriptors can outlive disconnect, TX completion waits while holding the context lock, and RX callbacks race with disconnect/suspend. Packet parsing is heavily device-variant-specific, especially `0xffdc` and pad stabilization logic.

## Test/Build Signals
Build requires USB, input, and rc-core support. Runtime signals include successful rc/input/display registration, protocol switching between iMON and RC6 MCE, panel keys, pad mouse/keyboard toggle, display writes, RF association sysfs behavior, suspend/resume URB resubmission, and clean disconnect with open display files.
