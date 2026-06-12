# Research: sources/linux/drivers/media/radio/radio-aztech.c

## Purpose
This ISA driver supports Aztech/Packard Bell radio cards using the `radio-isa` framework and LM7000 tuner programming.

## Important APIs/data structures
`struct aztech` embeds `radio_isa_card` and caches a small volume bitfield. Board callbacks include `aztech_alloc`, `aztech_set_pins`, `aztech_s_frequency`, `aztech_g_rxsubchans`, `aztech_g_signal`, and `aztech_s_mute_volume`. `aztech_driver` permits ports `0x350` and `0x358`, region size 8, stereo support, and max volume 3.

## Control flow
Module init registers up to two ISA instances. Framework probe validates/configures an I/O port, creates the V4L2 radio node, and calls board callbacks for frequency and mute/volume. Frequency changes call `lm7000_set_freq()` with Aztech-specific pin mapping. Tuner status reads I/O bits for mono/stereo and tuned/not-tuned. Mute maps volume to zero; unmute writes a two-bit volume encoding.

## Dependencies
The driver depends on ISA/HAS_IOPORT, `radio-isa`, `lm7000.h`, and V4L2 framework behavior supplied by `radio-isa.c`.

## Integration points
It integrates with `radio-isa` through `radio_isa_ops`, leaving querycap/tuner/frequency/control ioctls to the framework. LM7000 serial programming is adapted to the Aztech register layout.

## Risks
Only two jumper-selected I/O ports are valid. Volume is only 0-3 and encoded nonlinearly into output bits. Signal/stereo readings rely on hardware status bits that may be inverted or unstable on compatible clones.

## Test/build signals
Build requires `CONFIG_RADIO_AZTECH`. Runtime signals include V4L2 node creation at a valid port, successful LM7000 tune writes, correct mono/stereo reporting, and mute/volume controls affecting output bits.
