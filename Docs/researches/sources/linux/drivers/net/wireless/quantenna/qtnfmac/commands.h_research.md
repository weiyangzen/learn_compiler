# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/commands.h

## Purpose
This header exposes the QLINK command API used by the rest of the qtnfmac driver. It is the public boundary between cfg80211/core logic and the firmware command marshalling implemented in `commands.c`.

## Important APIs/Data Structures
The declarations cover firmware initialization/deinitialization, hardware and MAC capability discovery, interface add/change/delete, band and regulatory updates, AP lifecycle, management frame registration/transmit/appended IEs, station information and station management, key management, scan/connect/disconnect, interface up/down, survey statistics, channel switching, channel query, CAC start, ACL updates, power management, tx power, WoWLAN, bridge upper-device changes, and OWE update handling. The header directly references `struct qtnf_bus`, `struct qtnf_wmac`, `struct qtnf_vif`, `struct cfg80211_*` types, `struct station_info`, and `enum nl80211_*` values.

## Control Flow
This file has no executable control flow. It defines which firmware operations are callable by other modules. The call pattern implied by these prototypes is: core/cfg80211 code gathers kernel-side request data, calls a `qtnf_cmd_*` function, and receives a Linux errno-style result after the command layer serializes and exchanges QLINK messages with firmware.

## Dependencies
It includes `linux/nl80211.h`, `core.h`, and `bus.h`. Those headers pull in qtnfmac state containers and cfg80211-facing definitions. The implementation depends on the QLINK protocol declarations in `qlink.h`, although that dependency is indirect here through `core.h` and `commands.c`.

## Integration Points
`core.c` uses the firmware lifecycle, hardware info, MAC info, band info, interface, bridge, and PHY update commands. The cfg80211 implementation is expected to use most of the operational commands for AP/STA, scan, security, regulatory, channel, power, and management-frame workflows. `event.c` pairs with some commands by reporting asynchronous completion or follow-up state, such as scan completion, join/leave, external auth, and OWE events.

## Risks
Because this header is the command-layer ABI inside the driver, prototype drift can break many files at once. Several functions accept pointers to cfg80211 structures whose layout varies across kernel versions, so build failures can occur when the source snapshot and target kernel API are out of sync. Functions that take mutable buffers, such as MAC address pointers and cfg80211 request structures, rely on callers preserving lifetimes until command marshalling is complete.

## Test/Build Signals
Compile all qtnfmac objects that include this header to catch cfg80211 API mismatches early. Link-time failures here identify missing implementations in `commands.c` or stale callers. Runtime smoke tests should confirm basic firmware attach, interface creation, scan, connection, AP start/stop, key add/delete, regulatory notification, survey query, and tx power get/set because they represent the exported command surface.
