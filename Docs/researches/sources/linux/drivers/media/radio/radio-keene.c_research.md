# Research: sources/linux/drivers/media/radio/radio-keene.c

## Purpose
This USB V4L2 driver controls the Keene FM transmitter. It exposes a radio modulator interface for transmit frequency, stereo mode, mute, power level, preemphasis, and audio compression gain.

## Important APIs/data structures
`struct keene_device` holds USB/V4L2/video devices, control handler, lock, command buffer, cached frequency, TX and PA settings, stereo/mute/preemphasis state. `keene_cmd_main()` sends the main frequency/mute/play command; `keene_cmd_set()` sends TX/stereo/preemphasis settings. V4L2 callbacks implement modulator get/set, frequency get/set, controls, and querycap.

## Control flow
Probe filters a shared Logitech USB ID by product string, allocates state/buffer, creates controls, registers V4L2 device, initializes the video device as TX, stores USB interface data, sends an initial non-playing command after a hardware settle delay, registers a radio node, and sets up controls. Control and ioctl paths update cached state and send HID-style USB control reports. Suspend sends idle mode; resume waits, restores set command, and restarts at cached frequency.

## Dependencies
The driver depends on USB HID-class interface matching, V4L2 modulator APIs, control/event helpers, and USB control message reports of length 8. It accepts 76-108 MHz.

## Integration points
Userspace sees a V4L2 radio transmitter (`VFL_DIR_TX`) with modulator ioctls and controls. The device shares a USB ID with Logitech AudioHub, so product-string filtering is part of hardware integration.

## Risks
Product-string matching is brittle but necessary to avoid binding the wrong device. Control operations send USB commands immediately and must hold consistent cached state. The power-level conversion uses a fixed formula and stored PA byte, so user values outside the documented control range would misprogram if control validation failed.

## Test/build signals
Build requires `CONFIG_USB_KEENE`. Runtime signals include correct product filtering, V4L2 modulator node registration, successful command reports, and suspend/resume restoring transmit settings.
