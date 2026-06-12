# Research: sources/linux/drivers/media/radio/radio-shark.c

## Purpose
`radio-shark.c` drives the original Griffin radioSHARK USB receiver. It handles USB tuning and optional LEDs; audio is provided by the separate USB audio device.

## Important APIs/Data Structures
`struct shark_device` stores USB state, V4L2 device, embedded `snd_tea575x`, optional LED work/class devices, transfer buffer, and cached tuner value. `shark_tea_ops` provides `write_val` and `read_val` callbacks for the TEA575x helper. LED support registers blue, blue-pulse, and red class devices when LED class support is configured.

## Control Flow
Probe validates interrupt endpoints, allocates buffers, gives the V4L2 device a numbered name, registers LEDs, registers V4L2, fills the TEA575x structure, and calls `snd_tea575x_init()`. Tuning writes a 4-byte shift value through USB interrupt OUT endpoint `0x05`; status reads first sends a request and then reads interrupt IN endpoint `0x83`. Disconnect stops the TEA575x helper under its mutex, unregisters LEDs, and drops the V4L2 device reference.

## Dependencies
The driver uses USB interrupt messages, V4L2 device support, the `snd_tea575x` helper, workqueues, optional LED class APIs, and kernel allocation helpers.

## Integration Points
`snd_tea575x` provides the V4L2 radio interface. USB core owns device lifetime and power callbacks. LED class exposes hardware LEDs outside V4L2.

## Risks
The hardware cannot report stereo/mono directly, so the driver infers stereo from FM band and mono bit. USB transfers are synchronous and slow, prompting a cache to avoid redundant writes. LED work shares the transfer buffer with tuner operations, so lifetime ordering and disconnect cancellation matter.

## Test/Build Signals
Build requires USB and TEA575x; LED behavior depends on `CONFIG_LEDS_CLASS`. Runtime signals include endpoint validation, successful TEA575x init, tuning via V4L2, optional LED class devices, resume retuning, and clean disconnect without pending work use.
