# Research: sources/linux/drivers/net/wireless/st/cw1200/wsm.h

## Purpose
This header defines the CW1200 WSM firmware ABI: command and indication ids, rate/status/filter constants, packed request/response structures, MIB payload structures, inline MIB helper wrappers, TX/RX descriptors, command-buffer state, and queue-id conversions.

## Important APIs/Data Structures
- Rate, scan, power-save, queue, HT, TX/RX status, reset, key, filter, and WSM status constants encode firmware protocol values.
- `struct wsm_hdr`, `struct wsm_tx`, and `struct wsm_rx` describe transport and data-path metadata.
- Command structures include configuration, reset, scan, join, set-PM, BSS params, key add/remove, EDCA, switch-channel, start, beacon transmit, update IE, map link, and many MIB payloads.
- Inline helpers wrap `wsm_read_mib()`/`wsm_write_mib()` for output power, beacon wakeup, thresholds, counters, station id, filters, beacon filtering, operational mode, templates, protected management, block ack, association mode, retry policies, EtherType/UDP filters, keepalive, multicast, ARP, P2P PS, multi-TX confirms, UAPSD, and internal TX-rate override.
- `struct wsm_buf` holds a growable command buffer cursor.
- `struct wsm_cmd` tracks a single outstanding command with lock, pointer, length, argument, command id, return code, and done flag.

## Control Flow
Callers build a typed structure and call either an out-of-line WSM command function or an inline MIB helper. The helper serializes the structure through `wsm_write_mib()` or invokes a command wrapper in `wsm.c`. On receive, WSM ids from this header drive `wsm_handle_rx()` dispatch to confirmation or indication handlers. TX data descriptors use queue and link-id macros to embed firmware routing in WSM headers.

## Dependencies
The header includes Linux spinlock definitions and forward-declares `struct cw1200_common`. It assumes Linux integer/endian types, mac80211 queue conventions, and firmware ABI layout compatibility with the implementation in `wsm.c` and data path in `txrx.c`.

## Integration Points
- Used by CW1200 station, scan, power-save, TX/RX, key, and BH code as the primary firmware-control contract.
- `wsm_set_tx_rate_retry_policy()` is used by `txrx.c` retry-policy upload.
- `wsm_get_tx()` and `wsm_txed()` are called by the hardware transport/BH layer.
- MIB helpers are configuration shortcuts for higher-level driver setup.

## Risks
- The header is ABI-heavy; field order, packing, endianness, enum values, or id constants must stay firmware-compatible.
- Many inline helpers pass stack structs directly to `wsm_write_mib()`, so structure padding and initialization are important.
- Some ids are literal numeric constants in `wsm.c` rather than named here, making drift harder to audit.
- Queue-id conversion assumes Linux and WSM queue ordering remain inverse-compatible.

## Test/Build Signals
- Compile-time signal includes structure field references from all CW1200 modules and inline helper type checking.
- Runtime signal is successful firmware startup, command confirmation matching, data TX/RX, and MIB configuration acceptance.
- ABI-sensitive changes should be tested with real firmware or protocol-level trace comparison.
