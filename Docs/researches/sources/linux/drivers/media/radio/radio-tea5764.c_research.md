# Research: sources/linux/drivers/media/radio/radio-tea5764.c

## Purpose
`radio-tea5764.c` is an I2C V4L2 driver for the NXP TEA5764 FM radio chip used in Motorola EZX phones. It supports FM tune, mono/stereo mode, mute, signal reporting, and chip power down.

## Important APIs/Data Structures
`struct tea5764_device` holds V4L2 state, control handler, I2C client, video device, cached TEA5764 registers, and mutex. `struct tea5764_regs` models the full read register block; `struct tea5764_write_regs` models the writable subset. Helpers implement endian-safe I2C reads/writes, frequency conversion, power-up/down, audio mode, and mute.

## Control Flow
Probe registers V4L2, creates mute control, reads registers, validates manufacturer/chip ID, initializes stereo/mute/power-down state, and registers the radio node. `VIDIOC_S_FREQUENCY` validates tuner/type, treats frequency zero as a legacy power-down request returning `-EINVAL`, otherwise powers up and writes the PLL frequency. Tuner query refreshes registers and reports stereo flag, RSSI-derived signal, AFC, and audio mode.

## Dependencies
The driver depends on I2C transfers, V4L2 common/ioctl/device/control/event APIs, endian helpers, mutexes, and module parameters `radio_nr` and `use_xtal`.

## Integration Points
It binds as an I2C driver named `radio-tea5764`. Userspace interacts via a V4L2 radio node. Board configuration can influence oscillator handling with the `use_xtal` module parameter.

## Risks
The zero-frequency power-down behavior is explicitly non-compliant but preserved for compatibility. I2C read/write errors are sometimes logged but not propagated by void helpers. The supported FM range is fixed to European 87.5-108 MHz despite comments about Japanese ranges.

## Test/Build Signals
Build requires I2C and V4L2. Runtime checks include successful ID validation (`0x5764` chip, `0x002b` manufacturer low bits), radio registration, tune readback, mute control effect, stereo/signal reporting, and power-down during remove or zero-frequency set.
