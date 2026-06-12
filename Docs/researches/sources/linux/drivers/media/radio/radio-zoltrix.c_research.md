# Research: sources/linux/drivers/media/radio/radio-zoltrix.c

## Purpose
`radio-zoltrix.c` supports the Zoltrix Radio Plus ISA card, not later Zoltrix variants. It uses `radio-isa` for V4L2 plumbing and implements custom frequency, volume, stereo, and signal operations.

## Important APIs/Data Structures
`struct zoltrix` embeds `struct radio_isa_card` and stores current volume plus mute state. `zoltrix_ops` implements mute/volume, frequency, stereo retune, rx subchannel detection, and signal strength. The driver supports ports `0x20c` and `0x30c`.

## Control Flow
Module init registers up to two ISA devices. Mute/volume writes direct port sequences and confirms by reading `io + 3` or `io + 2`. Frequency setting validates nonzero frequency, computes a frequency word, merges it into a fixed 64-bit bitmask, clocks 45 bits through the card with microsecond delays, sends a termination sequence, then reapplies mute/volume. Stereo changes are handled by retuning with the current stereo state.

## Dependencies
The file depends on `radio-isa`, port I/O, V4L2 framework types, mutex support through common code, sleeps, and microsecond delays.

## Integration Points
The common ISA framework registers the V4L2 node and invokes the card callbacks. This file provides stereo capability, max volume 15, and hardware-specific status interpretation.

## Risks
Comments document inconsistent signal flags and non-linear low-volume behavior. Signal and stereo detection depend on repeated reads matching magic values such as `0xcf`. Frequency programming uses fixed timing and a hard-coded bitmask sequence.

## Test/Build Signals
Build requires the radio ISA framework. Runtime evidence includes successful probe, working volume/mute, nonzero-frequency validation, tuning over FM range, stereo/subchannel reporting for known stations, and no resource leaks on remove.
