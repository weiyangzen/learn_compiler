# Research: sources/linux/drivers/media/rc/xbox_remote.c

## Purpose
This USB driver supports original Xbox DVD Movie Playback Kit IR receivers from Microsoft and Gamester. Unlike raw IR receivers, it reports decoded scancodes directly to rc-core using the Xbox DVD protocol.

## Important APIs/data structures
`struct xbox_remote` stores the rc device, USB device and interface, interrupt URB, input buffer, and rc name/physical path strings. The USB ID table matches Gamester `0x040b:0x6521` and Microsoft `0x045e:0x0284`.

Key functions include `xbox_remote_rc_open`, `xbox_remote_rc_close`, `xbox_remote_input_report`, `xbox_remote_irq_in`, `xbox_remote_rc_init`, `xbox_remote_initialize`, probe, disconnect, and USB driver registration.

## Control flow
Probe validates a single interrupt IN endpoint with nonzero packet size, allocates driver state and an `RC_DRIVER_SCANCODE` device, allocates an input buffer and URB, builds rc name/path strings, assigns `RC_MAP_XBOX_DVD`, initializes the rc device, fills the interrupt URB, registers rc-core, and stores interface data.

The URB is submitted on rc device open and killed on close. Completion validates the six-byte report format, extracts a little-endian 16-bit key code from bytes 2 and 3, calls `rc_keydown` with `RC_PROTO_XBOX_DVD`, and resubmits the URB unless the status indicates unlink/shutdown.

## Dependencies
The driver depends on USB interrupt URBs, USB input ID helpers, rc-core scancode devices, slab allocation, and the Xbox DVD keymap/protocol definitions.

## Integration points
It integrates with rc-core through `RC_DRIVER_SCANCODE`, `rc_keydown`, open/close callbacks, allowed protocol `RC_PROTO_BIT_XBOX_DVD`, and default map `RC_MAP_XBOX_DVD`. It integrates with USB hotplug through the USB ID table and `module_usb_driver`.

## Risks
Report validation uses `urb->actual_length != 6 || urb->actual_length != data[1]`, so any length mismatch is rejected; this is strict and assumes `data[1]` always equals 6. URB submission is tied to rc-core open/close, so no events arrive before userspace opens the input device. There is no suspend/resume handler in this file.

## Test/build signals
Build signals are the USB ID table and `module_usb_driver`. Tests should cover both vendor IDs, endpoint validation, open/close URB submission, malformed report lengths, scancode reporting to input, disconnect while open, and repeated URB resubmission after successful reports.
