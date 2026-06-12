# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mux_codec.c

## Purpose
This file encodes and decodes IOSM MUX command and data frames. It handles MUX Lite and Aggregation command blocks, flow-control commands, DL packet delivery, UL datagram aggregation, queue-level tables, and recycling consumed ADB SKBs.

## Important APIs/Data Structures
Exports include `ipc_mux_dl_acb_send_cmds`, `ipc_mux_netif_tx_flowctrl`, `ipc_mux_dl_decode`, `ipc_mux_ul_adb_finish`, `ipc_mux_ul_adb_update_ql`, `ipc_mux_ul_data_encode`, `ipc_mux_ul_encoded_process`, and `ipc_mux_ul_trigger_encode`. It operates on command headers, ACBH/CMDH, ADGH, ADBH/ADTH, QLTH, FCTH, sessions, and the `mux_adb` accumulator.

## Control Flow
Command send allocates an ACB SKB, writes a Lite or Aggregation command header, queues it on the MUX channel, and optionally waits for a response. DL decode dispatches by signature: ADBH for aggregated data, ADGH for Lite data, FCTH for credits, ACBH/CMDH for commands and responses. UL transmit queues packets per session, schedules encoding, rounds through sessions, checks flow-control credits/byte thresholds, emits ADGH or ADBH/ADTH frames, queues TDs, and delays doorbells when needed.

## Dependencies
It depends on IMEM ops, task queue, PCIe SKB/DMA helpers, WWAN receive/flow-control hooks, nospec array bounds, uevent timeout reporting, and MUX constants.

## Integration Points
IMEM DL pipe processing calls `ipc_mux_dl_decode`; WWAN transmit calls `ipc_mux_ul_trigger_encode`; UL completion calls `ipc_mux_ul_encoded_process`; MUX session management sends commands through `ipc_mux_dl_acb_send_cmds`.

## Risks
Frame parsing is offset-heavy and length-sensitive. Bounds mistakes, incorrect `if_id` handling after `wwan_q_offset`, flow-credit underflow, or failure to recycle ADB SKBs can break data transfer.

## Test/Build Signals
Signals include valid signature dispatch, DL packets reaching `ipc_wwan_receive`, open/close responses completing, flow-control ACKs, UL pending bytes decreasing on completion, and no ADB allocation starvation under traffic.
