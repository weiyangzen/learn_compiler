# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.h

## Purpose
This header defines the nominal Broadcom extended TLV layout and declares packing helpers implemented in `xtlv.c`.

## Important APIs/Data Structures
`struct brcmf_xtlv` is the default 16-bit ID, 16-bit length, flexible data layout. `enum brcmf_xtlv_option` provides `BRCMF_XTLV_OPTION_ALIGN32`, `BRCMF_XTLV_OPTION_IDU8`, and `BRCMF_XTLV_OPTION_LENU8`. Public helpers are `brcmf_xtlv_data_size()` and `brcmf_xtlv_pack_header()`.

## Control Flow
The header contains no executable flow. The option bits control the packing branches in `xtlv.c`.

## Dependencies
It depends on Linux fixed-width integer types and `BIT()`. Consumers must include it when constructing XTLV command buffers for firmware interaction.

## Integration Points
The structure and options form a compact serialization contract for brcmfmac command payloads. `brcmf_xtlv_pack_header()` uses this header to write data compatible with firmware expectations.

## Risks
Although `struct brcmf_xtlv` describes a 16/16-bit nominal layout, option bits can produce shorter headers; callers must not assume `sizeof(struct brcmf_xtlv)` is always the on-wire header size. Option changes are ABI-sensitive for firmware command payloads.

## Test/Build Signals
Compile-time validation comes from consumers of XTLV helpers. Serialization tests should compare byte output against expected firmware wire layouts for each option combination.
