# Research: sources/linux/include/net/ieee80211_radiotap.h

## Purpose
Defines radiotap packet metadata header formats and constants for Wi-Fi capture/monitor mode metadata, including legacy, HT/VHT/HE, and EHT fields.

## Important APIs/Data Structures
`struct ieee80211_radiotap_header` models the fixed header and optional present bitmaps. Enums define presence bits, flags, channel flags, RX/TX flags, MCS, AMPDU, VHT, timestamp, HE, HE-MU, LSIG, zero-length PSDU, EHT, and U-SIG fields. Structs model VHT, HE, HE-MU, LSIG, TLV, vendor TLV/content, EHT U-SIG, and EHT payloads. `ieee80211_get_radiotap_len()` reads the unaligned little-endian header length.

## Control Flow
Packet producers set presence bits and append aligned field payloads according to radiotap layout. Parsers read the fixed header, walk extended present bitmaps, and use the enumerated constants to interpret field data. This header only provides definitions and the length accessor.

## Dependencies
Depends on kernel helpers and unaligned little-endian access.

## Integration Points
Used by mac80211/cfg80211 monitor-mode paths, packet injection/capture, drivers reporting PHY metadata, and userspace tools consuming radiotap fields.

## Risks
Radiotap data is packed and often unaligned, so direct aligned loads are unsafe. Presence bits include extension and vendor namespace semantics. EHT and HE fields have dense masks where incorrect bit selection changes reported PHY metadata.

## Test/Build Signals
Signals include monitor capture radiotap length correctness, parser handling of extended presence bitmaps, HT/VHT/HE/EHT metadata validation, vendor namespace TLVs, and unaligned-access-safe builds.
