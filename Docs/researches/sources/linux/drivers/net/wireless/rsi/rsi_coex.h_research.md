# Research: sources/linux/drivers/net/wireless/rsi/rsi_coex.h

## Purpose
`rsi_coex.h` declares the common coexistence interface used when RSI 91x devices operate with Wi-Fi and Bluetooth sharing the same transport/firmware. It provides queue counts, card-ready indication identity, the coexistence control block, and public attach/send/receive hooks.

## Important APIs/data structures
- `COMMON_CARD_READY_IND` identifies the common card-ready indication in coexistence context.
- `NUM_COEX_TX_QUEUES` defines the number of coexistence scheduler queues.
- `struct rsi_coex_ctrl_block` stores coexistence queue state, including SKB queues for protocol traffic.
- `rsi_coex_attach()` initializes coexistence state for a `struct rsi_common`.
- `rsi_coex_detach()` tears it down.
- `rsi_coex_send_pkt()` queues or sends packets for a protocol type.
- `rsi_coex_recv_pkt()` handles received coexistence frames from firmware/common RX dispatch.

## Control flow
This header has declaration-only control flow. The common init code decides whether coexistence is active by mapping `oper_mode` to `common->coex_mode`. If active, it calls `rsi_coex_attach()`. RX frames from `RSI_COEX_Q` are routed to `rsi_coex_recv_pkt()`. Bluetooth HCI sends call back into the common driver through `rsi_coex_send_pkt()` via protocol ops. Common deinit calls `rsi_coex_detach()` after detaching Bluetooth context.

## Dependencies
- Includes `rsi_common.h`, so coexistence sees shared RSI event, thread, queue, and adapter declarations.
- Depends on Linux SKB queues through the included common/main headers.
- Implemented by the coexistence source file outside this work item, but declared here for `rsi_91x_main.c` and transport teardown.

## Integration points
- Used by `rsi_91x_main.c` for optional common coexistence initialization and RX dispatch.
- Used by Bluetooth shim code through exported protocol operations.
- Used by USB/SDIO disconnect paths to detach Bluetooth and coexistence cleanly.
- Bridges Wi-Fi management/data and BT management/data queueing decisions in mixed operating modes.

## Risks
- Conditional compilation with `CONFIG_RSI_COEX` means callers must guard references or provide stubs elsewhere.
- Queue count and protocol type expectations must match the implementation and firmware queue IDs.
- Coexistence attach must be ordered after common queues/locks are initialized and before BT attach can send packets.
- Incorrect coex mode mapping can route card-ready or BT frames to Wi-Fi management instead of coexistence.

## Test/build signals
- Build signals include successful compilation with `CONFIG_RSI_COEX=y` and `CONFIG_RSI_COEX=n`.
- Runtime success signals: coex attach succeeds for BT operating modes, BT card-ready triggers HCI attach, and Wi-Fi/BT packets are routed to the correct queues.
- Failure signals: unresolved coexistence symbols, BT packets appearing on invalid Wi-Fi queues, or detach leaving queued coexistence SKBs.
