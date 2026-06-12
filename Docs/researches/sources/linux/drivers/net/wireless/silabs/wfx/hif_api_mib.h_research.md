# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_api_mib.h

## Purpose
`hif_api_mib.h` defines WF200 Management Information Base IDs and payload structures used to configure persistent firmware behavior.

## Important APIs/Data Structures
It defines MIB IDs for operational power mode, multi-message TX confirmations, filters, counters, MAC address, RTS/slot/TX power, templates, beacon wake/filtering, block ack, association mode, U-APSD, retry policies, PMF, keepalive, and ARP filtering. Structures include counter tables, template frames, beacon filters, TX retry policies, and power/filter settings.

## Control Flow
`hif_tx_mib.c` constructs these structures and sends them through `wfx_hif_write_mib()` or reads counters through `wfx_hif_read_mib()`. Station, scan, key, debug, and main code call those wrappers as state changes.

## Dependencies
It includes `hif_api_general.h` for common constants and types.

## Integration Points
This header is the firmware configuration contract for most non-frame WFX behavior: association, AP operation, filtering, power save, diagnostics, and TX policy control.

## Risks
MIB IDs and packed payloads must match firmware API version behavior. Flexible arrays and struct-size calculations must be correct. Some MIB availability differs by firmware API version, as seen in counter-table handling.

## Test/Build Signals
Signals include successful MIB read/write confirmations, debugfs counters, AP beacon template updates, U-APSD/PM tests, and retry-policy uploads under traffic.
