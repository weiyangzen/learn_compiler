# Research: sources/linux/drivers/input/tablet/pegasus_notetaker.c

## Purpose
This file implements a USB input driver for the Pegasus Mobile Notetaker EN100 and equivalent digital pen devices. It switches the hardware into XY mode and reports pen coordinates, tip, side button, and battery warnings.

## Important APIs/Data Structures
`struct pegasus` stores the report buffer, input device, USB device/interface, interrupt URB, power-management mutex, open state, names, and deferred initialization work. Core helpers are `pegasus_control_msg`, `pegasus_set_mode`, `pegasus_parse_packet`, `pegasus_irq`, and `pegasus_init`. USB callbacks include probe, disconnect, suspend, resume, and reset-resume.

## Control Flow
Probe restricts control to interface 0, validates the interrupt endpoint and packet size, allocates resources, initializes work, sets ABS/key capabilities, and registers input. Open takes an autosuspend reference, submits the URB, and sends the XY mode command. Special command packets schedule mode reinitialization work. Suspend kills the URB and cancels work; reset-resume reprograms mode before resubmitting if open.

## Dependencies
The file depends on USB input helpers, HID set-report requests, workqueues, runtime PM helpers, mutexes, interrupt URBs, and input core APIs.

## Integration Points
It matches PegasusTech EN100 USB IDs and registers `pegasus_notetaker` with autosuspend support. The input device sets both direct and pointer properties because the hardware behaves as a pen input surface.

## Risks
Mode-setting control transfers are required for useful data; failures unwind open or reset-resume. Work items must be canceled before close/suspend teardown. The coordinate range is hard-coded and the parser drops pen-up packets with zero coordinates.

## Test/Build Signals
Build follows `CONFIG_TABLET_USB_PEGASUS`. Runtime signals include successful control message length, XY mode after open and device button events, battery-low warnings, autosuspend transitions, and resumed URB delivery after reset-resume.
