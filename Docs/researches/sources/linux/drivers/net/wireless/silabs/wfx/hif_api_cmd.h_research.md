# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_api_cmd.h

## Purpose
`hif_api_cmd.h` defines the WF200 command, confirmation, indication, TX/RX, scan, PM, key, and link-management HIF ABI.

## Important APIs/Data Structures
It defines request/confirmation IDs, indication IDs, scan request/complete structures, TX request/confirmation structures, RX indication metadata, join/start/BSS/PM/key/link structs, key-type unions, event IDs, and link ID limits. Most structures are packed firmware wire formats.

## Control Flow
Runtime code fills these structures in `hif_tx.c`, `hif_tx_mib.c`, `data_tx.c`, `scan.c`, `sta.c`, and `key.c`; received HIF messages are decoded by `hif_rx.c` and `data_rx.c`.

## Dependencies
It includes `hif_api_general.h` for the common HIF message header, status values, rate constants, and Ethernet/mac80211 sizing constants.

## Integration Points
This is the firmware command contract shared by all WFX data path, scan, station, and key-management code.

## Risks
Bitfields, packed layout, flexible arrays, and endian annotations must match firmware exactly. Command ID collisions or structure-size changes can break request/confirmation matching or corrupt payload parsing.

## Test/Build Signals
Signals include successful HIF command round-trips for reset, scan, join, TX, key add/remove, PM, and EDCA, plus RX indication parsing under traffic.
