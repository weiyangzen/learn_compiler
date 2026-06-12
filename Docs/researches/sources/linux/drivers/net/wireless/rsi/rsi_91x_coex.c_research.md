# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_coex.c

## Purpose
This file implements RSI WLAN/BT coexistence queuing and scheduling. It routes common, WLAN, and BT packets into coexistence queues, runs a kernel thread for BT/common-side scheduling, receives common indications, and attaches/detaches coexistence state.

## Important APIs/Data Structures
Public functions are `rsi_coex_recv_pkt()`, `rsi_coex_send_pkt()`, `rsi_coex_attach()`, and `rsi_coex_detach()`. Main state is `struct rsi_coex_ctrl_block`, including `coex_tx_qs[]`, a scheduler thread object, and back-pointer `priv`. Queue selectors are `enum rsi_coex_queues` and HAL queue IDs map through `rsi_map_coex_q()`.

## Control Flow
Attach allocates and initializes the coexistence control block, queue heads, event, and scheduler thread. `rsi_coex_send_pkt()` maps the HAL queue to a coexistence queue. Common and WLAN queues are sent immediately through management/data send paths, while BT packets are queued and wake the coex TX thread. The thread waits on its event, drains scheduled packets via `rsi_coex_sched_tx_pkts()`, and exits when marked done. Receive handling recognizes common card-ready and sleep-notify indications and dispatches them to core management handlers.

## Dependencies
The file depends on RSI common/core structures, management send/receive helpers, HAL send functions, Bluetooth packet send support, SKB queues, and the driver’s event/thread abstraction.

## Integration Points
`CONFIG_RSI_COEX` includes this file in the core module. Core TX paths call `rsi_coex_send_pkt()` when coexistence mode is active. HAL/bus receive paths can call `rsi_coex_recv_pkt()` for common queue indications. Attach/detach pair with device initialization and removal.

## Risks
`rsi_coex_determine_coex_q()` overwrites `q_num` as it checks queues, so later non-empty queues take priority over earlier ones. Only BT queued packets are actually transmitted in the scheduler body, making queue mapping policy significant. Interface-down handling returns status for non-internal packets without sending them.

## Test/Build Signals
Build signals include `CONFIG_RSI_COEX` object inclusion and references resolving to management/HAL helpers. Runtime signals include coex thread creation, BT packets draining after events, card-ready/sleep indications handled, and queues purged on detach.
