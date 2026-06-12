# Research: sources/linux/drivers/input/joystick/twidjoy.c

## Purpose
This file implements a joystick-mode driver for the first Handykey Twiddler RS-232 chording keyboard. It exposes the front/top buttons and tilt sensor as a game controller rather than a keyboard.

## Important APIs and Data Structures
- `struct twidjoy_button_spec` maps packed button-bit fields to Linux button codes.
- `twidjoy_buttons` describes four three-choice finger rows plus six one-bit thumb/base buttons.
- `struct twidjoy` stores input device, packet index, five-byte packet buffer, and physical path.
- `twidjoy_process_packet()` decodes button state and signed X/Y tilt axes.
- `twidjoy_interrupt()` uses packet MSB rules to regain synchronization.

## Control Flow
On serio connect, the driver allocates state, creates a `Handykey Twiddler` input device, configures X/Y axes and all mapped buttons, opens serio, and registers input. Incoming bytes begin a new packet when bit 7 is clear; continuation bytes must have bit 7 set. Once five bytes are buffered, `twidjoy_process_packet()` reports mutually exclusive row buttons, individual thumb/base buttons, signed tilt axes, and synchronizes.

## Dependencies
The file depends on serio, input, module, slab, and kernel APIs. It binds `SERIO_TWIDJOY` and reports `BUS_RS232`.

## Integration Points
It registers through `module_serio_driver(twidjoy_drv)`. The input device exposes `ABS_X`, `ABS_Y`, `EV_KEY`, and optional autorepeat is not implemented. It is intended for the original RS-232 Twiddler, not the PS/2 Twiddler2.

## Risks
The row decoding assumes only one button per three-button row can be active; unexpected firmware behavior may clear or misreport combinations. Axis ranges configured as `-50..50` are narrower than the signed decode range, so calibration assumptions matter. Packet sync relies only on MSB layout, with no checksum. The comments mention Twiddler keyboard use, but the implementation intentionally does not emit keyboard scancodes.

## Test and Build Signals
Build needs serio and input support. Runtime validation should include packets with valid start/continuation MSBs, malformed bytes that test resync, all button rows, all individual top buttons, and positive/negative tilt reports on `ABS_X` and `ABS_Y`.
