# Research: sources/linux/include/linux/ieee80211-nan.h

## Purpose
This header defines Wi-Fi Aware NAN operation-mode bits, device capability bits, NAN attribute IDs, wire-format NAN attribute structures, and an iterator for NAN attributes.

## Important APIs/Data Structures
Constants cover NAN PHY operation modes, 80+80/160 MHz support, PNDL support, antenna count bit positions/masks, device capabilities, and base attribute IDs. `struct ieee80211_nan_attr` stores an attribute ID, little-endian length, and flexible data payload. `struct ieee80211_nan_master_indication` carries master preference and random factor. `struct ieee80211_nan_anchor_master_info` describes anchor master rank/address/preference plus hop count and AMBTT. `for_each_nan_attr` iterates length-delimited attributes.

## Control Flow
NAN parsing walks a byte buffer with `for_each_nan_attr`, stopping when the next attribute header or payload would exceed the provided data length. Consumers switch on `attr` and cast `data` to the appropriate packed structure after validating the per-attribute length.

## Dependencies
The header relies on kernel fixed-width types, little-endian types, `ETH_ALEN`, and `le16_to_cpu()`. It does not include `linux/types.h` or `linux/if_ether.h` directly in this file, so users must include it from a context where those are already available or indirectly provided.

## Integration Points
Wireless NAN discovery and Wi-Fi Aware management-frame handling consume these definitions. The attribute iterator is the main parsing integration point for vendor-independent NAN attributes.

## Risks
The iterator validates generic NAN attribute boundaries but not semantic lengths for each attribute type. Callers must check `length` before reading specific payload structures. Misspelling in `NAN_OP_MODE_PNDL_SUPPRTED` is part of the API spelling and should not be silently corrected in users without updating all references.

## Test/Build Signals
Build signals are NAN-capable wireless code compiling with the header. Runtime tests should include empty buffers, truncated attribute headers, truncated payloads, multiple attributes, master indication parsing, and unknown attribute skipping.
