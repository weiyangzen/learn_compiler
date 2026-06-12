# Research: sources/linux/sound/soc/mediatek/common/mtk-dai-adda-common.h

## Purpose

This header defines MediaTek ADDA rate-code enums and declares shared rate transformation helpers.

## Important APIs and Data Structures

- `enum adda_input_mode_rate` defines downlink rate codes from 8 kHz through 192 kHz.
- `enum adda_voice_mode_rate` defines uplink rate codes, including 48 kHz HD.
- `enum adda_rxif_delay_data` defines RX interface delay selections for MISO paths.
- Prototypes: `mtk_adda_dl_rate_transform()` and `mtk_adda_ul_rate_transform()`.

## Control Flow

There is no runtime control flow; implementation is in `mtk-dai-adda-common.c`.

## Dependencies

It forward-declares `struct mtk_base_afe`; callers must provide normal integer typedefs through kernel headers.

## Integration Points

SoC-specific ADDA drivers include this header to program register fields using common rate-code constants and helpers.

## Risks

Enum numeric values must match hardware register encodings. Changing them affects all SoC ADDA users.

## Test and Build Signals

Successful compilation of ADDA users and correct audio sample-rate programming validate the header contract.
