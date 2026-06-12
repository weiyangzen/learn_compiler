# Research: sources/linux/sound/pci/ac97/ac97_id.h

## Purpose

`ac97_id.h` defines symbolic AC97 codec vendor/device IDs used by the AC97 codec implementation and codec-specific patch logic. It turns raw 32-bit vendor IDs into named constants for register filtering, feature quirks, and codec matching.

## Important APIs and Data Structures

- Analog Devices constants include `AC97_ID_AD1819`, `AC97_ID_AD1881`, `AC97_ID_AD1885`, `AC97_ID_AD1886`, `AC97_ID_AD1980`, and related revisions.
- Realtek constants include `AC97_ID_ALC100`, `AC97_ID_ALC650*`, `AC97_ID_ALC655`, `AC97_ID_ALC658*`, and `AC97_ID_ALC850`.
- SigmaTel constants include `AC97_ID_STAC9700`, `STAC9704`, `STAC9705`, `STAC9708`, `STAC9721`, `STAC9744`, and `STAC9756`.
- Other families include Asahi Kasei, TriTech, Cirrus Logic, Yamaha, VIA/ICEnsemble, C-Media, and STMicroelectronics IDs.
- `AC97_ID_CS_MASK` masks revision bits for Cirrus codec IDs.

## Control Flow

The header has no executable control flow. `ac97_codec.c` includes it and compares `ac97->id` against these constants in register validity filters, SPDIF special cases, Realtek jack detection, vendor-specific quirk logic, and codec tables.

## Dependencies

This header only depends on C preprocessor support. The numeric values are AC97 vendor ID encodings read from `AC97_VENDOR_ID1` and `AC97_VENDOR_ID2`.

## Integration Points

The constants integrate with `snd_ac97_valid_reg()`, codec ID lookup tables, patch functions included through `ac97_patch.c`, and hardware tuning helpers. They also make codec-specific conditions readable and less error-prone than raw hex values.

## Risks

Incorrect IDs or masks can cause the wrong codec patch, invalid register access filtering, or missing workarounds. Some definitions represent families or revisions; exact-match use where a mask is required can miss compatible variants. The header is intentionally declarative, so it must stay aligned with the larger codec ID table in `ac97_codec.c`.

## Test/Build Signals

Build signals include successful inclusion from `ac97_codec.c` without duplicate or missing symbols. Runtime signals include recognized codec names, correct patch selection, expected register filtering for listed codecs, and board quirks applying only to intended codec IDs.
