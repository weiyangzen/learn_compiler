# Research: sources/linux/sound/pci/ice1712/amp.h

## Purpose

This header declares identifiers and codec constants for the ICE1724 AUDIO2000/AV-710 board-support file. It supplies model description strings, subvendor IDs, WM8728 I2C address/register constants, and the external card-info array declaration.

## Important APIs/Data Structures

- `AMP_AUDIO2000_DEVICE_DESC` expands to the ALSA device-description fragments for AMP Ltd AUDIO2000 and Chaintech AV-710.
- `VT1724_SUBDEVICE_AUDIO2000` is currently defined as dummy ID `0x00030003`; the real `0x12142417` AUDIO2000 definition is disabled with `#if 0`.
- `VT1724_SUBDEVICE_AV710` is `0x12142417`, sharing the real AUDIO2000 ID noted in comments.
- `WM_DEV`, `WM_ATTEN_L`, `WM_ATTEN_R`, `WM_DAC_CTRL`, and `WM_INT_CTRL` define the WM8728 I2C device address and register offsets used by `amp.c`.
- `extern struct snd_ice1712_card_info snd_vt1724_amp_cards[];` exposes the board-info table.

## Control Flow

This header has no runtime control flow. It is included by `amp.c`, where the constants drive card matching and WM8728 initialization.

## Dependencies

The header depends on `struct snd_ice1712_card_info` being declared before or through surrounding ICE1712/ICE1724 headers in users of this file. It uses only preprocessor definitions and an extern declaration.

## Integration Points

- `amp.c` consumes all WM constants and subdevice IDs.
- The ICE1724 card-description aggregation can consume `AMP_AUDIO2000_DEVICE_DESC`.
- The card-info array is exported by declaration to the broader ICE1724 board selection logic.

## Risks

- The AUDIO2000 physical subdevice ID conflicts with AV-710 according to the comments. The dummy ID avoids collision but means true AUDIO2000 matching depends on external detection behavior.
- Header-only constants can easily drift from the board initialization code if WM8728 support is expanded.
- The description macro uses string-fragment concatenation; missing commas or escapes would affect device-description aggregation.

## Test/Build Signals

- Build validation is successful compilation of `amp.c` with this header and resolution of `snd_vt1724_amp_cards`.
- Matching behavior should be checked for AV-710 and any AUDIO2000 path that expects the dummy ID.
- WM register constants are indirectly validated by observed I2C initialization of AV-710.
