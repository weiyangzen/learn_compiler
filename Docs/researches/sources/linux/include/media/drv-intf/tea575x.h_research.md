# Research: sources/linux/include/media/drv-intf/tea575x.h

## Purpose
This header defines the shared V4L2/ALSA helper interface for TEA5757/TEA5759 AM/FM tuner chips. It abstracts either direct 25-bit value access or three-pin bit-banging and stores tuner state for a radio video device.

## Important APIs/Data Structures
- `TEA575X_FMIF`, `TEA575X_AMIF`, and pin bit macros define intermediate frequencies and serial pin bits.
- `struct snd_tea575x_ops` lets low-level drivers provide either `write_val`/`read_val` or `set_pins`/`get_pins`/`set_direction`.
- `struct snd_tea575x` stores V4L2 device/file/video objects, tuner capabilities, mute/stereo/tuned state, hardware value, band/frequency, mutex, ops/private data, identity strings, control handler, and optional external initialization callback.
- Public helpers enumerate bands, get tuner state, seek, initialize hardware, register/unregister the V4L2 radio device, and set frequency.

## Control Flow
A sound-card or radio driver fills `snd_tea575x` and low-level ops, then calls `snd_tea575x_init()`. V4L2 file operations and helper functions serialize through the mutex, translate user frequency/seek requests to TEA575x hardware values, write or bit-bang the chip, and update state. `snd_tea575x_exit()` unregisters and cleans up.

## Dependencies
The header includes V4L2 UAPI, controls, video-device, and V4L2-device headers. It uses `struct module`, `struct file`, and kernel mutex support through included media/kernel headers.

## Integration Points
It bridges ALSA-hosted tuner hardware to the V4L2 radio API. Low-level card drivers supply pin or value operations while the helper owns common tuner behavior and device registration.

## Risks
Drivers must provide one complete operation model; partial pin/value callbacks will fail. Hardware that cannot read data or mute must set the capability booleans correctly. Frequency units and band selection must match V4L2 expectations. The radio device lifetime must be synchronized with parent sound-card removal.

## Test/Build Signals
Tests should initialize and remove a TEA575x radio device, tune FM/AM/Japan bands where supported, seek, mute/unmute, read tuner status, and exercise both direct-value and pin-bit-bang operation paths.
