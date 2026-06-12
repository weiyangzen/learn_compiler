# Research: sources/linux/drivers/media/radio/radio-aimslab.c

## Purpose
This legacy ISA driver supports the AimsLab RadioTrack/RadioReveal FM card through the shared `radio-isa` framework and the LM7000 tuner helper.

## Important APIs/data structures
`struct rtrack` embeds `radio_isa_card` and tracks analog volume position. Board callbacks are `rtrack_alloc`, `rtrack_set_pins`, `rtrack_s_frequency`, `rtrack_g_signal`, `rtrack_s_mute_volume`, and `rtrack_initialize`. `rtrack_driver` describes allowed I/O ports, module parameters, region size, stereo support, max volume, and framework callbacks.

## Control flow
Module init registers an ISA driver for up to two instances. The framework allocates `rtrack`, claims a configured port, calls `rtrack_initialize()` to drive volume up and mute, sets up controls, and tunes the default frequency. Frequency changes call `lm7000_set_freq()` with a board-specific pin writer. Mute/volume writes directly to the I/O port and uses delays to step analog volume.

## Dependencies
The driver depends on ISA I/O ports, `radio-isa`, `lm7000.h`, V4L2 controls through the framework, and allowed ports `0x20f` or `0x30f`.

## Integration points
`radio-isa.c` supplies the V4L2 radio node and ioctl/control surface. The LM7000 helper supplies serial tuner programming; this file translates abstract pins to AimsLab register bits while preserving volume/mute state.

## Risks
Volume control is time-based and uses blocking millisecond delays, so cached `curvol` must remain accurate. Signal strength is a simple inverted I/O bit and may be imprecise. There is no custom probe callback, so users normally need a valid I/O parameter unless broader framework probing is enabled.

## Test/build signals
Build requires `CONFIG_RADIO_RTRACK` selecting the ISA framework. Runtime signals include successful region reservation, initial mute, frequency programming through LM7000 pins, and V4L2 tuner/control compliance.
