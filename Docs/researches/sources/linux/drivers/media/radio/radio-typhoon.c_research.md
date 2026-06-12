# Research: sources/linux/drivers/media/radio/radio-typhoon.c

## Purpose
`radio-typhoon.c` drives the Typhoon/EcoRadio ISA card through the shared `radio-isa` framework. The hardware has digital frequency control and coarse speaker-volume control, with mute emulated by detuning and lowering volume.

## Important APIs/Data Structures
`struct typhoon` embeds `struct radio_isa_card` and tracks whether the card is currently detuned for mute. `typhoon_ops` provides allocation, frequency, and mute/volume callbacks. Module parameters include I/O ports, radio numbers, and `mutefreq` in kHz.

## Control Flow
Init validates `mutefreq` is within 87-108 MHz and registers up to two ISA devices. Frequency setting approximates the card's nonlinear transfer curve with a polynomial and writes the result to offsets `io + 4`, `io + 6`, and `io + 8`. Mute/volume maps the 16-bit framework volume to two bits, writes those bits to `io` and `io + 2`, and switches frequency to/from `mutefreq` when muting or unmuting.

## Dependencies
The file depends on `radio-isa`, ISA port I/O, module parameters, and V4L2 framework types through the common helper.

## Integration Points
`radio-isa` supplies user-visible V4L2 radio behavior. This driver supplies supported ports `0x316` and `0x336`, region size 8, card name, stereo capability, and maximum volume 3.

## Risks
Mute is not a true hardware mute and intentionally detunes to a configured frequency. The polynomial frequency approximation is hardware-specific. The line output has no mute/volume according to comments, so V4L2 volume may only affect speaker output.

## Test/Build Signals
Build requires radio ISA support. Runtime signs are successful `mutefreq` validation, region claim, coarse volume changes, detune/retune on mute transitions, stable tuning, and clean unregister.
