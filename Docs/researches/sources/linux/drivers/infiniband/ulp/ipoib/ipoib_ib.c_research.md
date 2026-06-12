# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_ib.c

## Purpose
`ipoib_ib.c` implements the default UD data path and core IB-device lifecycle for IPOIB. It allocates receive buffers, posts receive WRs, handles UD RX/TX completions, maps and unmaps TX DMA, schedules NAPI from CQs, sends UD packets, reaps deferred AHs, opens/stops the IB device, drains CQs during teardown, and reacts to port/P_Key/GID changes through flush work.

## Important APIs and Data Structures
Exported functions include `ipoib_create_ah()`, `ipoib_free_ah()`, `ipoib_dma_map_tx()`, `ipoib_dma_unmap_tx()`, `ipoib_rx_poll()`, `ipoib_tx_poll()`, `ipoib_ib_rx_completion()`, `ipoib_ib_tx_completion()`, `ipoib_napi_schedule_work()`, `ipoib_send()`, `ipoib_reap_ah()`, `ipoib_ib_dev_open_default()`, `ipoib_ib_dev_stop_default()`, `ipoib_ib_dev_open()`, `ipoib_ib_dev_stop()`, `ipoib_ib_dev_up()`, `ipoib_ib_dev_down()`, `ipoib_drain_cq()`, flush workers, `ipoib_ib_dev_cleanup()`, and `ipoib_event()`. It uses `struct ipoib_rx_buf`, `struct ipoib_tx_buf`, `struct ipoib_ah`, `struct ipoib_qp_state_validate`, shared CQ WC arrays, and ring indices in `ipoib_dev_priv`.

## Control Flow
Open checks P_Key presence, starts AH reaping, calls lower `rn_ops->ndo_open()`, sets initialized state, initializes the UD QP, posts all receives, opens CM listening, and enables NAPI. CQ callbacks schedule RX or TX NAPI. RX polling dispatches completions to CM or UD handlers based on WR ID flags. The UD RX handler validates status, replaces the receive buffer before consuming the old one, classifies host/broadcast/multicast packets from GRH data, drops local multicast loopback, strips GRH, restores the pseudo header, updates stats, and passes packets to GRO. TX maps skb fragments, builds SGEs, supports LSO when GSO is present, sets checksum flags, stops the net queue when rings fill, posts sends, and advances ring counters only after success.

Stop disables NAPI, stops CM, moves the UD QP to error, drains completions with a timeout, frees pending work on timeout, resets the QP, and rearms receive CQ notification. Flush work maps IB events to light, normal, or heavy refresh: light invalidates paths and flushes multicast, normal downs/ups the device, and heavy updates P_Key and may reopen resources.

## Dependencies
The file depends on RDMA verbs for AH/QP/CQ/DMA operations, `rdma_ah_attr`, port/P_Key/GID query helpers, Linux NAPI and skb helpers, IP/TCP header parsing for LSO, workqueues, and the IPOIB multicast/path/CM helpers declared in `ipoib.h`.

## Integration Points
`ipoib_verbs.c` creates the CQs/QP whose completions are consumed here. `ipoib_main.c` invokes open/stop/up/down, `ipoib_send()` through `rdma_netdev`, and flush work from netdev operations. `ipoib_cm.c` shares CQs and ring accounting for CM completions. `ipoib_multicast.c` relies on AH creation and reaping.

## Risks
Correctness depends on DMA unmap symmetry, replacing RX buffers before delivery, and ring counter consistency across UD and CM (`global_tx_head/tail`). Teardown assumes CQ drain completion within five seconds and force-frees on timeout. Successful completions are converted to flush errors during drain to avoid delivering packets after down. QP state recovery from SQE is asynchronous and only handles SQE to RTS.

## Test and Build Signals
Build should cover checksum/TSO capability paths and CM/no-CM configurations. Runtime signals include NAPI receive/send under load, multicast loopback filtering, TX queue stop/wake behavior, GSO/SG/checksum offload, interface down/up without leaked receives, P_Key/GID/LID event flushing, and absence of DMA mapping warnings.
