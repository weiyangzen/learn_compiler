# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/qlink_util.h

## Purpose
`qlink_util.h` declares QLINK conversion helpers and provides inline SKB/TLV builders plus TLV iteration macros. It is the shared interface used by qtnfmac command construction and response parsing code.

## Important APIs/data structures
- Inline SKB append helpers: `qtnf_cmd_skb_put_buffer()`, `qtnf_cmd_skb_put_tlv_arr()`, and `qtnf_cmd_skb_put_tlv_u32()`.
- Conversion declarations for interface types, channel width masks, channel definitions, hidden SSID policy, ACL data, bands, DFS state, channel flags, and regulatory rules.
- `qtnf_utils_is_bit_set()` declaration for fixed-size bitmap probing.
- `qlink_for_each_tlv()` iterates `struct qlink_tlv_hdr` entries from a payload with `QLINK_ALIGN` padding.
- `qlink_tlv_parsing_ok()` checks whether an iterator ended exactly at the expected aligned payload end.

## Control flow
The inline append helpers grow an SKB and fill QLINK TLV metadata before copying payload bytes. The TLV loop macro advances from one TLV to the next while enough bytes remain for the header and declared value length. Parsing completion is checked by comparing the final pointer with the aligned payload end.

## Dependencies
The header includes `<linux/types.h>`, `<linux/skbuff.h>`, `<net/cfg80211.h>`, and `qlink.h`. It depends on SKB allocation discipline from callers, endian conversion helpers, `round_up()`, `QLINK_ALIGN`, and the packed TLV header layout.

## Integration points
- Command builders use the inline functions to append scalar and array TLVs.
- Firmware response parsers use the TLV loop macros to walk variable-length QLINK payloads.
- `qlink_util.c` provides the non-inline conversion implementations declared here.
- The header is part of the boundary between qtnfmac command/event code and cfg80211-facing structures.

## Risks
- The append helpers do not check SKB tailroom; callers must allocate enough space.
- `qtnf_cmd_skb_put_tlv_arr()` rounds allocation size but only copies `arr_len`, so consumers must ignore padding bytes.
- `qlink_for_each_tlv()` trusts the TLV length field for pointer stepping after its bounds checks; malformed lengths must be followed by `qlink_tlv_parsing_ok()`.
- Any mismatch between `QLINK_ALIGN` here and firmware TLV alignment would break variable payload parsing.

## Test/build signals
- Compile coverage checks prototypes against implementation and SKB helper use.
- Runtime validation should include TLV payloads with zero-length, unaligned length, multiple TLVs, and truncated final TLVs.
- Useful failure signals are TLV parsing rejection, command response parse errors, or SKB tail overrun diagnostics from kernel debugging options.
