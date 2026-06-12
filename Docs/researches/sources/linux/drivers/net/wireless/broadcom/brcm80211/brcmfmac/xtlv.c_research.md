# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/xtlv.c

## Purpose
This file implements packing helpers for Broadcom extended TLV records. It supports variable-width ID and length fields and optional 32-bit record alignment.

## Important APIs/Data Structures
`brcmf_xtlv_header_size()` computes the effective header size from `BRCMF_XTLV_OPTION_IDU8` and `BRCMF_XTLV_OPTION_LENU8`. `brcmf_xtlv_data_size()` returns header plus data size, rounded to 4 bytes when `BRCMF_XTLV_OPTION_ALIGN32` is set. `brcmf_xtlv_pack_header()` writes ID/length fields using either 16-bit little-endian or 8-bit encodings and optionally copies payload bytes.

## Control Flow
Packing branches on the ID/length width option mask: 16/16, 8/8, 8/16, or 16/8. Unexpected option combinations warn and return. If an 8-bit length is requested, the function warns for lengths greater than 255 and truncates the copy length to one byte.

## Dependencies
It depends on Linux unaligned little-endian helpers, `roundup()`, `WARN()`, `WARN_ON()`, and the structure/options from `xtlv.h`.

## Integration Points
The helpers are shared serialization utilities for brcmfmac firmware/vendor commands that need XTLV payloads. They provide consistent header sizing and byte layout independent of host alignment.

## Risks
Callers must allocate at least `brcmf_xtlv_data_size()` bytes before packing. Length truncation for `BRCMF_XTLV_OPTION_LENU8` is warned but still proceeds, which can silently copy a shortened payload. The helpers pack only one TLV header and payload; they do not validate aggregate buffer boundaries.

## Test/Build Signals
Build coverage comes from consumers including `xtlv.h`. Unit-style tests should verify all four ID/length width combinations, 32-bit alignment sizing, unaligned destination buffers, null data payloads, and 8-bit length overflow warnings.
