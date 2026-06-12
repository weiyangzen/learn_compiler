# Research: sources/linux/include/linux/ieee80211-mesh.h

## Purpose
This header defines IEEE 802.11s mesh frame headers, mesh configuration elements, path-selection/root-announcement structures, flags, and action-code enums used by mesh networking code.

## Important APIs/Data Structures
Important structures are `struct ieee80211s_hdr`, `struct ieee80211_mesh_chansw_params_ie`, `struct ieee80211_meshconf_ie`, and `struct ieee80211_rann_ie`. Constants define mesh ID length, address-extension flags, power-save flags, PREQ flags, channel-switch parameter flags, mesh capability flags, mesh formation bits, RANN flags, mesh action codes, synchronization methods, path protocols, path metrics, and root-mode identifiers.

## Control Flow
Mesh data handling reads `struct ieee80211s_hdr` after the 802.11 header and interprets address-extension flags to determine address fields. Mesh management parsing maps IE payloads onto packed structures. HWMP and root-mode code uses PREQ/RANN flags and action-code enums to drive path selection, root announcements, and mesh peer behavior.

## Dependencies
The header includes `linux/types.h` and `linux/if_ether.h`. It depends on the broader wireless stack for frame parsing, element IDs, endian conversion, and mesh path-management implementation.

## Integration Points
mac80211 mesh mode, HWMP path selection, mesh peer link management, channel switching, synchronization, and root announcement logic integrate through these structures and constants.

## Risks
Packed wire structures require explicit endian conversion. Mesh address-extension flags affect header length, so incorrect interpretation can shift payload parsing. Vendor-specific path/sync identifiers are allowed, so code must not assume only default HWMP/airtime values. Mesh channel-switch flags can affect network-wide behavior if misparsed.

## Test/Build Signals
Build signals are mesh-enabled wireless configurations. Runtime tests should cover mesh data frame parsing with each address-extension mode, mesh configuration IE parsing, RANN/PREQ behavior, channel-switch propagation, and root-mode state transitions.
