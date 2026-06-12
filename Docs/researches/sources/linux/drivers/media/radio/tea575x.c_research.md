# Research: sources/linux/drivers/media/radio/tea575x.c

## Purpose
This file provides reusable V4L2 radio support routines for TEA5757/TEA5759 AM/FM tuner chips, historically used by ALSA sound card drivers that expose radio devices.

## Important APIs/Data Structures
The driver operates on `struct snd_tea575x` from the media driver-interface header. Exported APIs include `snd_tea575x_set_freq`, `snd_tea575x_enum_freq_bands`, `snd_tea575x_g_tuner`, `snd_tea575x_s_hw_freq_seek`, `snd_tea575x_hw_init`, `snd_tea575x_init`, and `snd_tea575x_exit`. Static band descriptors cover FM, Japan FM, and AM. Low-level pin access is abstracted through `tea->ops`, with optional direct read/write value callbacks.

## Control Flow
Frequency setting converts V4L2 low-frequency units to chip PLL values with FM/AM IF offsets and writes a 25-bit control word. Reads reverse that conversion and update tuned/stereo state. V4L2 ioctls expose tuner status, frequency get/set, band enumeration, and hardware seek. Initialization tests readback when available, sets a default FM frequency, initializes mute control if supported, registers a radio video device, and exports cleanup through `snd_tea575x_exit`.

## Dependencies
The file depends on V4L2 device/ioctl/control/event APIs, timing delays, and board-specific `snd_tea575x_ops` for GPIO/PIO access.

## Integration Points
Board drivers provide hardware pin operations and call `snd_tea575x_init`. User space sees a V4L2 radio node with tuner and optional hardware seek/mute capabilities.

## Risks
Hardware seek is blocking and timing-sensitive. Some boards cannot read data back, disabling seek and hardware verification. Frequency math depends on band-specific IF offsets and 12.5 kHz FM steps.

## Test/Build Signals
Build coverage comes from users of `media/drv-intf/tea575x.h`. Runtime signals include successful readback probe, radio device registration, mute control setup, accurate frequency reports, and seek returning either a valid station or `-ENODATA`.
