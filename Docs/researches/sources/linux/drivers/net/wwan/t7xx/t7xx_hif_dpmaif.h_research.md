# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.h

## Purpose
Defines the high-level DPMAIF host-interface state for the T7xx data path. It describes SKB metadata, RX BAT/PIT state, TX DRB state, controller lifecycle state, interrupt parameters, callbacks into the network layer, and public HIF APIs.

## Important APIs/Data Structures
`struct t7xx_skb_cb` stores netif index, TX queue number, and RX packet type in `skb->cb`. RX structures include `dpmaif_cur_rx_skb_info`, `dpmaif_bat`, `dpmaif_bat_skb`, `dpmaif_bat_page`, `dpmaif_bat_request`, and `dpmaif_rx_queue`. TX state is `struct dpmaif_tx_queue`. Controller state is `struct dpmaif_ctrl`, with hardware info, queues, shared BAT requests, BAT release workqueue, TX thread, PM entity, and callbacks. Public APIs include HIF init/exit, modem-state callback, and ring-index helpers.

## Control Flow
The header defines the software model used by HIF implementation: shared BAT/fragment BAT tables feed RX queues; PIT rings describe received packets; DRB rings feed TX queues; callbacks hand packets and TX state changes to the network layer.

## Dependencies
Depends on Linux bitmap, page, netdevice, scheduler, SKB, locks, wait queues, workqueues, low-level DPMAIF definitions, T7xx PCI structures, and modem state monitor types.

## Integration Points
Included by DPMAIF HIF, RX, TX, and netdev modules. It is the central data-path contract between hardware programming and T7xx network-device code.

## Risks
Many structures are shared across concurrent IRQ, NAPI, workqueue, and TX-thread contexts. Atomic fields and spinlocks must be used consistently. `skb->cb` ownership must not conflict with upper network layers before delivery. Queue counts and ring index helpers must match low-level hardware definitions.

## Test/Build Signals
Compilation validates cross-file structure use. Runtime validation should include KASAN/KCSAN around RX/TX queues, SKB control buffer contents, BAT reference counting, and PM state transitions.
