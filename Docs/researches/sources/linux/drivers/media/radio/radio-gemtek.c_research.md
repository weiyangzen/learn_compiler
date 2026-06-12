# Research: sources/linux/drivers/media/radio/radio-gemtek.c

## Purpose
This ISA/PNP driver supports GemTek radio cards through the shared `radio-isa` framework. It bit-bangs a BU2614/BU2614FS tuner over GemTek-specific I/O bits and supports optional hard mute by turning off the PLL.

## Important APIs/data structures
`struct gemtek` embeds `radio_isa_card`, stores muted state, and caches a 32-bit BU2614 data word. Important helpers include `gemtek_bu2614_transmit`, `gemtek_convfreq`, `gemtek_alloc`, `gemtek_s_frequency`, `gemtek_s_mute_volume`, `gemtek_g_rxsubchans`, and `gemtek_probe`. The driver declares allowed I/O ports and optional PNP IDs.

## Control flow
Module init copies the `probe` module parameter into the framework driver, optionally registers PNP, and registers up to four ISA instances. Framework probe may call `gemtek_probe()` to toggle CE/CK/DA and validate the card. Frequency programming computes the BU2614 divisor, fills bitfields, and shifts 32 bits to hardware. Mute either toggles line mute or, with `hardmute`, programs the PLL off/on around mute changes.

## Dependencies
The driver depends on ISA/HAS_IOPORT, optional PNP, `radio-isa`, I/O port operations, and V4L2 surface supplied by the framework.

## Integration points
`radio-isa.c` handles V4L2 registration and standard tuner controls. This file provides GemTek-specific probing, stereo detection, mute, and frequency programming. PNP ID `ADS7183` covers AOpen FX-3D/Pro Radio.

## Risks
The protocol is reverse engineered and timing-sensitive. Automatic probing writes to I/O ports and can be unsafe. Hard mute changes PLL state, so unmute must retune from cached frequency. Stereo/rxsubchannel detection is based on a “no signal” bit rather than detailed signal metrics.

## Test/build signals
Build requires `CONFIG_RADIO_GEMTEK` and `RADIO_ISA`. Runtime signals include successful probe or PNP binding, BU2614 transmit sequences, V4L2 radio node creation, mute/hardmute behavior, and clean module exit with PLL off.
