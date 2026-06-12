# Research: sources/linux/drivers/net/wireless/marvell/libertas/types.h

## Purpose
`types.h` defines shared Libertas 802.11 information element and Marvell TLV structures. It is the lower-level type vocabulary used by firmware command payloads in `host.h` and mesh configuration code.

## Important APIs/data structures
Important IEEE IE structs include `ieee_ie_header`, CF/IBSS/FH/DS parameter sets, and PHY/SSID unions. Marvell TLVs include `mrvl_ie_header`, rates, SSID, wildcard SSID, channel scan, RSN, TSF, auth type, thresholds, beacon miss, probes, LED GPIO/behavior, and mesh IE/default structures. Constants define standard and proprietary TLV IDs including `TLV_TYPE_MESH_ID` and `TLV_TYPE_OLD_MESH_ID`.

## Control flow
The header has no executable flow. Other files allocate command buffers and embed these packed TLV structs into firmware commands or parse them from firmware responses.

## Dependencies
It includes Linux Ethernet and IEEE80211 headers plus byteorder definitions. It depends on packed layout and endian-annotated fields.

## Integration points
`host.h` includes this header and uses its structures in many command payloads. `mesh.c` builds `mrvl_meshie` and `mrvl_mesh_defaults` for mesh start and persistent config. Scan and association command code outside this listed subset also likely consumes the TLV definitions.

## Risks
These structures are firmware ABI and over-the-air IE shaped. Flexible arrays and packed layouts must be preserved. Mesh IE length calculations depend on `IEEE80211_MAX_SSID_LEN` and the exact `mrvl_meshie_val` layout.

## Test/build signals
Build signals come from all command users that include `host.h`. Runtime signals include valid scan TLVs, association IEs, event subscription TLVs, LED config, and mesh default/IE sysfs operations.
