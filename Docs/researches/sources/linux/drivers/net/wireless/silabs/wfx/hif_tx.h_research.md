# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_tx.h

## Purpose
`hif_tx.h` declares the WFX outbound HIF command API and command serialization state.

## Important APIs/Data Structures
`struct wfx_hif_cmd` contains the command mutex, ready/done completions, send buffer, receive buffer, receive length, and return status. The header declares HIF command wrappers for MIB read/write, start/reset/join, map link, key add/remove, PM, BSS params, EDCA, beacon transmit/update IE, scan/stop scan, configuration, and shutdown.

## Control Flow
Callers build high-level driver operations by invoking these wrappers, which serialize through `wfx_cmd_send()` and receive confirmations through `hif_rx.c`.

## Dependencies
It includes kernel types, mutexes, completions, and forward declarations for mac80211 and WFX structures.

## Integration Points
Included by station, scan, key, main, debug, data TX, and MIB code as the shared firmware command surface.

## Risks
The comment names the last `wfx_cmd_send()` parameter as `async`, while the implementation names it `no_reply`; call sites should follow behavior rather than the stale parameter label. Command APIs assume valid VIF and firmware state.

## Test/Build Signals
Signals include clean compilation of all HIF callers and successful command confirmations for each high-level feature.
