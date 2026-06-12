# Research: sources/linux/drivers/media/radio/dsbr100.c

## Purpose
This USB V4L2 radio driver controls the D-Link/GemTek DSB-R100 FM radio. It handles initialization, frequency setting, mute/on-off control, and tuner status; analog audio is handled outside the driver.

## Important APIs/data structures
`struct dsbr100_device` stores the USB device, video device, V4L2 device, mute control handler, transfer buffer, mutex, current frequency, stereo state, and mute state. Key functions include `dsbr100_setfreq`, `dsbr100_start`, `dsbr100_stop`, `dsbr100_getstat`, V4L2 tuner/frequency/control callbacks, USB probe/disconnect/suspend/resume, and release.

## Control flow
Probe allocates state and transfer buffer, registers a V4L2 device, creates a mute control, initializes the video device, stores USB interface data, defaults to muted at the minimum frequency, and registers a radio node. Setting frequency clamps to 87.5-108 MHz and sends a vendor control request when unmuted. Mute control calls stop or start; start turns the radio on and reapplies frequency. Disconnect unregisters the video node, disconnects the V4L2 device, and releases final resources via `v4l2_device_put`.

## Dependencies
The driver depends on USB control messages, V4L2 device/ioctl/control/event helpers, and one USB ID (`0x04b4:0x1002`). Frequency units follow V4L2 tuner low units (`FREQ_MUL = 16000`).

## Integration points
Userspace interacts through `/dev/radio*` V4L2 tuner ioctls and the audio mute control. USB power management calls stop/start around suspend/resume.

## Risks
Signal strength is inferred from stereo status only. Frequency writes are skipped while muted but still update cached frequency on successful path after unmute/start. Disconnect sends a best-effort mute command and must tolerate physical removal. The device only manages control, not digital audio samples.

## Test/build signals
Build requires `CONFIG_USB_DSBR`. Runtime signals include USB ID match, V4L2 radio node registration, successful vendor control messages for tune/on-off/status, and v4l2-compliance coverage for tuner controls.
