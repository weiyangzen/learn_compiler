# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_tx.c

## Purpose
`hif_tx.c` implements host-to-chip HIF request construction, synchronous command sending, MIB read/write helpers, scan/join/AP/PM/key/link commands, configuration, and shutdown.

## Important APIs/Data Structures
Key APIs are `wfx_init_hif_cmd()`, `wfx_cmd_send()`, `wfx_hif_read_mib()`, `wfx_hif_write_mib()`, `wfx_hif_scan()`, `wfx_hif_join()`, `wfx_hif_start()`, `wfx_hif_add_key()`, `wfx_hif_set_pm()`, and related wrappers. `struct wfx_hif_cmd` serializes one outstanding synchronous command.

## Control Flow
Wrappers allocate a HIF message, fill a command-specific body, call `wfx_fill_header()`, then send through `wfx_cmd_send()`. `wfx_cmd_send()` locks command state, exposes the request to BH via completion, queues TX work, optionally polls IRQ during probe, waits for confirmation, handles timeout/frozen-chip cases, and logs symbolic command/MIB failures.

## Dependencies
It depends on WFX core state, BH scheduling, `hwio`, debug symbol helpers, HIF command/general ABI, and mac80211 rate/channel/BSS structures.

## Integration Points
This is the central outbound firmware command layer used by main probe, scan, station, key, debug, MIB wrappers, and shutdown.

## Risks
Only one synchronous command can be in flight. Timeout paths freeze the chip and dump pending frames. Buffer length, interface ID mapping, and firmware API version differences must be handled exactly.

## Test/Build Signals
Signals include successful PDS/configuration, scan start/stop, join/start AP, MIB read/write, key add/remove, clean shutdown without reply, and timeout diagnostics when firmware is unresponsive.
