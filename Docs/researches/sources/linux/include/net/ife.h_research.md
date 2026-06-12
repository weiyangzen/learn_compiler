# Research: sources/linux/include/net/ife.h

## Purpose
Declares Inter-FE metadata encapsulation helpers for encoding, decoding, and walking IFE TLV metadata.

## Important APIs/Data Structures
When `CONFIG_NET_IFE` is enabled, APIs include `ife_encode()`, `ife_decode()`, `ife_tlv_meta_decode()`, `ife_tlv_meta_encode()`, and `ife_tlv_meta_next()`. The declarations use skb data pointers, metadata lengths, attribute types, data lengths, and total lengths.

## Control Flow
Callers encode IFE metadata into an skb, decode metadata length from a received skb, decode individual TLV metadata entries, encode TLVs, and advance to the next TLV. Disabled configs return NULL or success-like zero stubs.

## Dependencies
Depends on Ethernet device helpers, rtnetlink, and IFE UAPI definitions.

## Integration Points
Used by tc/actions or networking paths that carry metadata in IFE encapsulation.

## Risks
Disabled stubs make operations no-ops, so callers must handle NULL decode/encode results. The enabled `ife_tlv_meta_decode()` declaration includes an `ifehdr_end` bound pointer; callers need bounds-aware TLV parsing to avoid overruns. The disabled inline signature omits that bound parameter in this header version, which is a build-surface detail to watch across config combinations.

## Test/Build Signals
Signals include builds with and without `CONFIG_NET_IFE`, TLV encode/decode round trips, metadata length validation, and callers correctly handling NULL stubs.
