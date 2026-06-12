# Research: sources/linux/drivers/net/wireless/ti/wlcore/acx.h

## Purpose
Defines the common wlcore ACX firmware ABI: interrupt bits, information-element header, role/power enums, configuration payload structs, ACX IDs, constants, and helper prototypes.

## Important APIs and Data Structures
- Interrupt bit definitions cover watchdog, init complete, event mailboxes, command complete, hardware available, data, trace, and software watchdog.
- `struct acx_header` wraps wlcore command header plus ACX ID and payload length.
- Payload structs cover sleep, RX/TX lifetimes, slot time, multicast groups, timeouts, RTS, beacon filtering, connection monitor, coexistence, energy detection, events, feature config, TX power, wakeup, AID, preamble/CTS, rates, EDCA/TID, memory config/map, RX config, BET, ARP/PM/keepalive, RSSI/SNR triggers, HT, BA sessions, TSF, AP retry, PS config, FM coexistence, rate management, hangover, RX filters, and roaming stats.
- ACX ID enum assigns firmware IDs from wake conditions through feature/protection config.
- Declares the common ACX helper API implemented in `acx.c`.

## Control Flow
No executable flow is present. `acx.c` and other wlcore code instantiate these packed structs and submit them via firmware configure/interrogate commands.

## Dependencies
- Includes wlcore core and command headers.
- Uses mac80211/cfg80211 related types in prototypes and Ethernet/rate/filter constants through including contexts.

## Integration Points
This header is shared across wlcore common code and lower drivers. wl18xx includes it to extend ACX IDs and reuse common payloads such as host interface config bits and HT capability markers.

## Risks
- This is a broad firmware ABI surface; layout changes can break many unrelated features.
- ACX ID values must not conflict with chip-specific extensions.
- Flexible array RX filter structures and maximum table sizes must match firmware constraints.
- Prototype changes ripple through init, mac80211 callbacks, debugfs, and lower-driver code.

## Test/Build Signals
- Compile coverage is broad because many wlcore files include this header.
- Runtime validation comes from successful ACX command execution across boot, association, power management, filtering, rate control, aggregation, and diagnostics.
