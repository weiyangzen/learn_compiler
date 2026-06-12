# Research: sources/linux/drivers/net/ethernet/sfc/tc_counters.c

## Purpose
This file manages MAE TC counters for action-rule, conntrack, and outer-rule statistics. It allocates firmware counters, maps TC cookies to counters, consumes raw counter update packets on a dedicated channel, and updates neighbour usage for encapsulation actions.

## Important APIs/Data Structures
Two rhashtables map cookie indexes (`struct efx_tc_counter_index`) and firmware counter IDs (`struct efx_tc_counter`). Important public APIs include `efx_tc_init_counters()`, `efx_tc_destroy_counters()`, `efx_tc_fini_counters()`, `efx_tc_flower_allocate_counter()`, `efx_tc_flower_release_counter()`, `efx_tc_flower_get_counter_index()`, `efx_tc_flower_put_counter_index()`, `efx_tc_flower_find_counter_index()`, and the exported `efx_tc_channel_type`.

## Control Flow
Init creates both rhashtables. Counter allocation creates a counter, initializes lock/work/touched fields, asks MAE firmware for a counter ID, and inserts it by ID. Release removes the entry, frees the firmware counter, waits for RCU readers, flushes work, and frees memory. Cookie-index get either references an existing index or allocates a new firmware counter. Counter RX parses version 1 or version 2 packet formats, converts packed counter fields, calls `efx_tc_counter_update()`, records seen generations, and wakes flush waiters when needed.

## Dependencies
It depends on `tc_counters.h`, `tc_encap_actions.h`, `mae_counter_format.h`, `mae.h`, and `rx_common.h`. It uses rhashtable, RCU, workqueues, spinlocks, MAE counter firmware calls, RX buffer helpers, neighbour tables, and channel-type hooks.

## Integration Points
MAE integration is via `efx_mae_allocate_counter()`, `efx_mae_free_counter()`, `efx_mae_start_counters()`, `efx_mae_stop_counters()`, and counter credit work. Encap integration uses counter activity to refresh ARP/ND neighbour entries for tunnels. The core channel subsystem uses `efx_tc_channel_type` to dedicate an RX queue to raw counter packets.

## Risks
Counter ID reuse is handled by generation marks; incorrect mark comparison can corrupt stats. Counter updates can arrive after release, so RCU and generation checks are both required. Version 2 packet parsing relies on generated bitfield constants and alignment assumptions guarded by `BUILD_BUG_ON()`.

## Test/Build Signals
Build signals include MAE counter format constants and RX channel hooks resolving. Runtime signals include warnings for missing counter channels, bad packet versions or identifiers, inconsistent CT counter payloads, and unwanted in-flight updates. Tests should cover allocation/release, cookie refcounting, v1/v2 parsing, generation wrap behavior, and counter flush wakeups.
