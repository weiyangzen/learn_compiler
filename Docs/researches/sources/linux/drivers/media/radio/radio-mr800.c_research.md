# Research: sources/linux/drivers/media/radio/radio-mr800.c

## Purpose
`radio-mr800.c` drives the AverMedia MR 800 USB FM radio. The device provides tuning/control over USB while audio is delivered through an analog audio input handled outside this driver.

## Important APIs/Data Structures
`struct amradio_device` stores the USB device/interface, V4L2/video device, control handler, shared 8-byte command buffer, mutex, current frequency, stereo flag, and mute flag. The core transport API is `amradio_send_cmd()`, which sends a fixed command header over bulk endpoint 2 and optionally sends extra bytes or reads a reply from endpoint `0x81`.

## Control Flow
Probe allocates state and buffer, registers a V4L2 device, creates `V4L2_CID_AUDIO_MUTE`, initializes USB state through `usb_amradio_init()`, and registers the radio node. V4L2 ioctls call command helpers for mute, stereo/mono, frequency set/get, signal query, and hardware seek. Seek configures a search level, starts upward/downward search, polls the ready flag until timeout or signal, reads the found frequency, stops search, and retunes.

## Dependencies
The driver uses USB bulk messaging, V4L2 device/ioctl/control/event infrastructure, mutexes, and kernel timeout/sleep helpers. It matches `07ca:b800` HID-class USB devices.

## Integration Points
Userspace interacts through V4L2 radio ioctls and the mute control. USB core owns probe, disconnect, suspend, resume, and reset-resume. Disconnect unregisters the video device, mutes hardware, disconnects V4L2, and releases by `v4l2_device_put()`.

## Risks
The command protocol is reverse engineered and uses magic constants. Suspend/resume comments say power management still needs checking. Seek may sometimes produce out-of-range `curfreq`, noted directly in code. The shared buffer is protected by the video-device lock for V4L2 operations, but transport failures often leave cached state stale.

## Test/Build Signals
Build depends on USB and V4L2. Runtime evidence includes successful radio registration, command success for mute/frequency/stereo, signal reporting from `AMRADIO_GET_SIGNAL`, working blocking seek, and clean unplug without use-after-free warnings.
