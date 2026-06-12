# Research: sources/linux/include/net/psnap.h

## Purpose
Declares SNAP client registration APIs for datalink protocol handlers.

## Important APIs/Data Structures
`register_snap_client` and `unregister_snap_client` using `struct datalink_proto` and packet-type callbacks.

Source inventory: 4 structs, 0 enums, 0 callback typedefs, 0 macros, and 2 function declarations or inline helpers. Representative structs: `datalink_proto`, `sk_buff`, `packet_type`, `net_device`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `register_snap_client`, `unregister_snap_client`.

## Control Flow
Protocol handlers register an OUI/protocol client, receive matching SNAP frames through returned datalink protocol state, and unregister when the protocol is removed.

## Dependencies
The header has no direct `#include` dependencies beyond its guard. Its include guard is `_NET_PSNAP_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Bridges LLC/SNAP demultiplexing with protocol packet handlers and netdevice receive paths.

## Risks
The returned datalink protocol pointer owns receive dispatch state; unregister ordering must prevent packet delivery into unloaded code.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/psnap.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
