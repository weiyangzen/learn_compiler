# Research: sources/linux/sound/pci/ice1712/amp.c

## Purpose

This file provides low-level ICE1724 board support for Advanced Micro Peripherals AUDIO2000 and Chaintech AV-710 cards. It configures DAC/ADC counts, performs minimal WM8728 initialization for AV-710, adjusts an AC97 output pin setting, and exposes card-info entries consumed by the ICE1724 core.

## Important APIs/Data Structures

- `wm_put()` writes a WM8728 register/value pair over the ICE1724 I2C helper `snd_vt1724_write_i2c()` using the device/register constants from `amp.h`.
- `snd_vt1724_amp_init()` sets `ice->num_total_dacs` to 6 and `ice->num_total_adcs` to 2, and conditionally initializes the AV-710's additional WM8728 codec.
- `snd_vt1724_amp_add_controls()` adjusts AC97 register `0x5a` when an AC97 codec is present.
- `snd_vt1724_amp_cards[]` declares two `struct snd_ice1712_card_info` entries for Chaintech AV-710 and AMP Ltd AUDIO2000.

## Control Flow

The ICE1724 core matches a card-info entry by subvendor ID and invokes `chip_init`. `snd_vt1724_amp_init()` records the card's available converter counts. For AV-710, it iterates a small WM8728 initialization table to set left/right attenuation to 0 dB and select 24-bit I2S operation.

During control construction, the ICE1724 core calls `build_controls`. This file does not add ALSA controls of its own; it only clears bit `0x8000` in AC97 register `0x5a` through the AC97 cache when `ice->ac97` exists.

## Dependencies

The file depends on Linux delay/interrupt/init includes, ALSA core, and local `ice1712.h`, `envy24ht.h`, and `amp.h`. It relies on the ICE1724 I2C helper and optional AC97 helpers available through the included local headers.

## Integration Points

- `snd_vt1724_amp_cards[]` is the board-registration surface for the ICE1724 core.
- The AV-710 path integrates with a WM8728 codec on I2C address `WM_DEV`.
- The AC97 adjustment integrates with a VT1616 codec attached to the board, according to the source comments.
- The Makefile links `amp.o` into `snd-ice1724.o`.

## Risks

- AUDIO2000 uses a dummy subdevice ID in `amp.h`, while AV-710 uses the physical `0x12142417` ID. Matching behavior depends on how the ICE1724 core handles these card-info entries.
- AV-710 has an extra WM8728 on a shared PSDOUT/SPDIF path, but the source comments state mixer control for this codec is not supported.
- The AC97 register tweak is unconditional when AC97 exists; there are no board-specific ALSA controls in this file to expose or verify the changed routing.

## Test/Build Signals

- Build signal is successful inclusion of `amp.o` in `snd-ice1724.o` from the Makefile.
- Runtime validation should check that matching card-info entries set the correct DAC/ADC counts, AV-710 performs WM8728 I2C writes, and AC97 register `0x5a` is updated when an AC97 codec is present.
- Since no controls are added, user-visible validation is mainly through device detection and functional analog output.
