# Research: sources/linux/drivers/media/rc/igorplugusb.c

## Purpose
This file implements a USB raw IR receiver driver for IgorPlug-USB-compatible devices. It periodically requests buffered IR samples over vendor control transfers and passes them to rc-core.

## Important APIs/Data Structures
`struct igorplugusb` stores the rc device, USB control URB and setup request, polling timer, input buffer, device pointer, and physical path. Constants define the three-byte header, 36-byte hardware buffer, control requests `SET_INFRABUFFER_EMPTY` and `GET_INFRACODE`, and 85 us sample resolution.

## Control Flow
Probe validates a single control IN endpoint, allocates request/URB/buffer, fills a vendor IN control URB, allocates and configures an `RC_DRIVER_IR_RAW` device with protocol restrictions, registers it, stores interface data, and clears the hardware buffer. Completion handling either decodes returned IR data or schedules the next poll. Decoding handles firmware buffer wrap/overflow, emits pulse/space durations, appends a trailing timeout space, calls `ir_raw_event_handle`, and clears the buffer again.

## Dependencies
It depends on USB control URBs, timers, rc-core raw IR APIs, and USB input ID helpers.

## Integration Points
The USB ID table binds Atmel-manufacturer IgorPlug USB `03eb:0002` and Fit PC2 adapter `03eb:21fe`. rc-core receives raw samples using default map `RC_MAP_HAUPPAUGE`.

## Risks
The device stores only 36 pulse/space bytes, so several protocols are intentionally disabled. Overflow handling can still lose samples. The poll/timer/control-URB loop must be stopped carefully on disconnect with poisoned URBs and timer deletion.

## Test/Build Signals
Build under `CONFIG_IR_IGORPLUGUSB`. Runtime signals include USB bind, rc registration, repeated control polling, correct overflow warnings, excluded protocols in allowed mask, and clean disconnect without timer or URB use-after-free.
