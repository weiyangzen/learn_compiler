# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_main.c

## Purpose
`rsi_91x_main.c` owns the common RSI 91x driver core shared by SDIO and USB transports. It provides debug logging, common allocation/deallocation, TX scheduler thread setup, RX packet demultiplexing, and optional Bluetooth coexistence attachment glue.

## Important APIs/data structures
- `rsi_zone_enabled` and `rsi_dbg()` implement zone-based driver logging and are exported to other RSI modules.
- `g_proto_ops` is built under `CONFIG_RSI_COEX` to let the Bluetooth module send through coexistence, query host interface, and store Bluetooth context.
- `rsi_read_pkt()` parses received aggregate buffers, chooses the queue, and dispatches frames to Wi-Fi data, Wi-Fi management, coexistence, or Bluetooth handlers.
- `rsi_prepare_skb()` builds a mac80211 RX SKB from a firmware frame after descriptor and extended descriptor adjustment.
- `rsi_tx_scheduler_thread()` waits on the common TX event, runs `rsi_core_qos_processor()` when initialized, and uses transport-specific event timeouts when provided.
- `rsi_91x_init()` allocates `struct rsi_hw` and `struct rsi_common`, initializes queues, locks, power-save defaults, background-scan defaults, timers, completions, coex mode, and the TX thread.
- `rsi_91x_deinit()` stops the TX thread, purges queues, detaches coexistence, frees transport-private memory, and frees common/adapter objects.

## Control flow
Transport probe calls `rsi_91x_init(dev_oper_mode)` first. The function allocates the adapter and common control block, initializes all software TX queues, creates the TX scheduler kthread, applies default PS and background scan settings, initializes the ROC timer and WLAN completion, stores the requested operating mode, derives `coex_mode`, and optionally attaches the coexistence controller. On success `common->init_done` is set so the TX scheduler is allowed to process queued frames.

The TX scheduler thread loops until `thread_done` is set. On each iteration it asks the active transport for an event timeout, waits on `common->tx_thread.event`, resets the event, and calls `rsi_core_qos_processor(common)` if initialization is complete. That processor is outside the listed files, but this file owns the thread lifetime and event boundary.

RX data from SDIO and USB converges at `rsi_read_pkt()`. The function iterates through one or more frames in the host buffer, reads the frame descriptor length and offset, extracts queue number and payload length via RSI descriptor helpers, and then dispatches by queue. Wi-Fi data is copied into a fresh SKB and indicated to mac80211. Wi-Fi management goes to `rsi_mgmt_pkt_recv()`. Coexistence queue frames either go to `rsi_coex_recv_pkt()` when coex is active or to management receive for Wi-Fi-alone mode. Bluetooth management/data queues are compiled under coexistence; BT card-ready indications can immediately attach BT if MAC init is complete or defer attachment until later.

Deinit reverses the common setup. It kills the TX thread, purges software queues, detaches the BT module and coexistence block if present, clears `init_done`, and frees common, transport device, and adapter memory. Transport-specific disconnect code is responsible for killing RX paths and mac80211 state before calling this common deinit.

## Dependencies
- Linux module, firmware, kthread, completion, SKB queue, mutex, and timer APIs.
- RSI descriptor helpers and constants from `<net/rsi_91x.h>` and the local headers.
- Management receive/transmit functions from `rsi_mgmt.h`.
- TX QoS core from `rsi_91x_core.c` through `rsi_core_qos_processor()`.
- Optional coexistence hooks from `rsi_coex.h` and exported Bluetooth ops from `rsi_usb.h` or related headers.

## Integration points
- Exported entry points `rsi_91x_init()`, `rsi_91x_deinit()`, `rsi_read_pkt()`, `rsi_dbg()`, and `rsi_zone_enabled` are used by the SDIO, USB, management, mac80211, HAL, and coexistence modules.
- Transport modules install `adapter->host_intf_ops`, `check_hw_queue_status`, and `determine_event_timeout`; the common scheduler calls those hooks indirectly.
- RX dispatch connects transport packet delivery to mac80211 RX, firmware management state machine, and Bluetooth coexistence.

## Risks
- `rsi_read_pkt()` trusts descriptor length and offset fields enough to advance through aggregate buffers; malformed firmware data can cause rejected packets or truncated processing.
- The TX scheduler has a repeated `determine_event_timeout()` assignment in the source, which is harmless but suspicious and should be watched during refactors.
- Deinit frees `adapter->rsi_dev`; transport paths must not also free that object after common deinit.
- Coexistence attach/detach paths are conditional and depend on correct `oper_mode` to `coex_mode` mapping.
- Init failure after thread creation must kill the thread before freeing common state; the current paths handle the coex failure case explicitly.

## Test/build signals
- Build signals include exported GPL symbols and conditional compilation with and without `CONFIG_RSI_COEX`.
- Probe success should show common allocation, TX thread creation, correct coex mode selection, and `init_done = true`.
- Runtime RX signals include Wi-Fi data reaching `rsi_indicate_pkt_to_os()`, management frames reaching `rsi_mgmt_pkt_recv()`, and coex frames reaching the coex or BT handlers as appropriate.
- Teardown signals include TX thread completion, empty TX queues, no use-after-free of `rsi_dev`, and clean coexistence detach.
