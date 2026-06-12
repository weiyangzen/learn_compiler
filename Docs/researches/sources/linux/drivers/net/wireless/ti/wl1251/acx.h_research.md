# Research: sources/linux/drivers/net/wireless/ti/wl1251/acx.h

## Purpose
This header defines the WL1251 ACX firmware information-element ABI and declares helper functions for configuring and interrogating those ACX elements.

## Important APIs/Data Structures
- `struct acx_header` embeds `struct wl1251_cmd_header` plus ACX id and payload length.
- Packed ACX payloads cover firmware revision, sleep auth, data path params/responses, RX config, QoS queues, slot time, multicast table, service-period timeout, RTS, RSSI, beacon filtering, connection monitor, Bluetooth/WLAN coexistence, CCA, beacon/DTIM, event masks, frame rates, station id, feature config, TX power, default key, TSF, wake conditions, AID, preamble, CTS protection, firmware statistics, rate policy, memory config/map, TBTT/DTIM, BET, ARP filter, AC config, and TID config.
- Constants define default memory/ring sizes, RX filter bits, scan flags, interrupt bits, ACX ids, DOT11 ids, QoS defaults, and coexistence defaults.
- Function declarations expose all `wl1251_acx_*` helpers implemented in `acx.c`.

## Control Flow
Callers select an ACX helper or manually pass an `acx_header`-based buffer to `wl1251_cmd_configure()`/`wl1251_cmd_interrogate()`. `cmd.c` fills the common command header and ACX id/length before mailbox transfer. Firmware responses reuse the same packed layouts for queried elements.

## Dependencies
The header includes `wl1251.h` and `cmd.h`, requiring the core driver state and command header definitions. It depends on Linux bit macros, packed attributes, endian typedefs, and Ethernet address length definitions transitively available through included driver/kernel headers.

## Integration Points
- `acx.c` is the primary implementation consumer.
- `cmd.c` uses `struct acx_header` for generic configure/interrogate.
- `boot.c`, `event.c`, and `debugfs.c` consume selected helper declarations and constants.
- Other WL1251 subsystems use RX filter flags, interrupt bits, and ACX config helpers during init, scanning, association, and power save.

## Risks
- This is firmware ABI surface: packing, field order, field size, ids, and endian annotations must not change casually.
- Several structures use raw `u32` where firmware endian expectations are implicit.
- The memory-map structure uses `void *` fields for firmware addresses, which is risky on architectures where host pointer size differs from firmware address size.
- Large statistics and coexistence structures are easy to desynchronize from firmware documentation.

## Test/Build Signals
- Compile-time signal comes from every ACX helper and user of firmware constants.
- Runtime signal is firmware acceptance of ACX configure/interrogate commands, valid debugfs stats, correct interrupt masking, and successful data-path memory setup.
- ABI changes require real-device firmware validation or byte-level command trace comparison.
