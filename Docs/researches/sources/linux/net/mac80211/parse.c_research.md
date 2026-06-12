# Research: sources/linux/net/mac80211/parse.c

## Purpose

`parse.c` parses IEEE 802.11 information elements into `struct ieee802_11_elems`. It handles legacy, HT, VHT, HE, EHT, UHR, S1G, mesh, channel-switch, MBSSID, and multi-link elements, including CRC calculation, duplicate detection, profile inheritance, and element defragmentation.

## Important APIs/Data Structures

- `ieee802_11_parse_elems_full()` is the main parser and is exported for KUnit visibility.
- `ieee80211_parse_bitrates()` maps supported-rate IE bytes into a band bitrate mask.
- `struct ieee80211_elems_parse` embeds `struct ieee802_11_elems` first and adds parser-private scratch space, MLE defrag state, flags, and original basic MLE pointer.
- `struct ieee80211_elem_defrag` stores an element plus its container range for later `cfg80211_defragment_element()`.
- `ieee80211_parse_extension_element()` handles extension IE payloads.
- `ieee80211_parse_tpe()` decodes transmit power envelope forms into parsed TPE storage.

## Control Flow

The top-level parser allocates one scratch-backed object sized at three times the input length, initializes output metadata and TPE defaults, then optionally prepares a non-transmitted BSSID profile or an MLE per-STA profile. It parses the outer IE stream first, applying non-inheritance rules when needed. If a subprofile was found, it parses that profile afterward to override inherited values.

`_ieee802_11_parse_elems_full()` iterates elements, rejects duplicates for selected element IDs, optionally updates CRC for filtered elements, validates element lengths, and stores pointers/lengths into the embedded output struct. Extension elements are dispatched by extension ID and gated by connection mode. After iteration it flags invalid trailing bytes.

MBSSID handling finds the profile matching the requested non-transmitted BSS, merges it into scratch with cfg80211 helpers, validates the MBSSID index, and stores DTIM override metadata. MLE handling finds and defragments the basic Multi-Link element, extracts a complete per-STA profile for a requested link, sets up an inner parse region after the association fixed fields, and later defragments reconfiguration and priority-access MLEs.

## Dependencies

The parser relies heavily on cfg80211 element iteration, inheritance, MBSSID merge, BSSID generation, and defragmentation helpers. It also depends on mac80211 size validators for HE/EHT/UHR/MLE/TPE structures, kernel CRC32, bitmap duplicate tracking, KUnit export visibility, and many 802.11 struct definitions from mac80211/cfg80211 headers.

## Integration Points

The output `struct ieee802_11_elems` is consumed by association, beacon/probe processing, mesh, channel switch, rate, and capability negotiation code elsewhere in mac80211. CRC output supports change detection for selected elements. MBSSID and MLE profile handling lets callers parse logical BSS or link-specific views from a shared management frame.

## Risks

The output stores many pointers into either the original IE buffer or parser scratch buffer, so callers must free the returned object only after consuming those references. Scratch sizing and defragmentation offsets are important because MLE and MBSSID paths advance `scratch_pos`. Length checks are central to safety; missing one can expose out-of-bounds reads. Duplicate and non-inheritance behavior can alter which element wins, so spec changes in cfg80211 inheritance rules can change parse results.

## Test/Build Signals

Build signals include changes to WLAN element IDs, `struct ieee802_11_elems`, cfg80211 iterator APIs, or size validator signatures. Runtime parse signals are `parse_error` bits such as duplicate element, bad size, unexpected element, duplicate nested MLE basic, and invalid end. Useful tests include malformed/truncated IEs, duplicate singleton IEs, HE/EHT/UHR mode gating, MBSSID profile merge and DTIM override, MLE defragmentation, per-link profile parsing, and bitrate mask conversion.
