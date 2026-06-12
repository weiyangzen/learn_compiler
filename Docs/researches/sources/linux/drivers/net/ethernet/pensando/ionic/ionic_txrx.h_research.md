# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_txrx.h

## Purpose
- Declares the public TX/RX data-path functions exported by Ionic queue processing.
- Provides the interface used by LIF setup, NAPI registration, netdev transmit, queue teardown, and XDP transmit integration.

## Important APIs/Data Structures
- RX APIs: `ionic_rx_fill()`, `ionic_rx_empty()`, `ionic_rx_napi()`, `ionic_txrx_napi()`, and `ionic_rx_service()`.
- TX APIs: `ionic_tx_flush()`, `ionic_tx_empty()`, `ionic_tx_napi()`, and `ionic_start_xmit()`.
- XDP API: `ionic_xdp_xmit()`.
- Forward-declares `struct bpf_prog` so RX refill can accept an XDP program without requiring full BPF declarations here.

## Control Flow
- LIF/queue setup code calls refill and NAPI functions through these prototypes after queues and page pools are ready.
- Netdev operations call `ionic_start_xmit()` for SKB TX and `ionic_xdp_xmit()` for XDP frame TX.
- Queue stop/reset paths use flush and empty functions to reclaim descriptors and buffers.

## Dependencies
- Depends on kernel networking types such as `struct napi_struct`, `struct sk_buff`, `struct net_device`, `struct xdp_frame`, and `netdev_tx_t` via surrounding includes.
- Depends on Ionic core queue and completion types such as `struct ionic_queue` and `struct ionic_cq`.

## Integration Points
- Included by `ionic_txrx.c` and by driver components that register NAPI/netdev callbacks or manage queue lifetimes.
- Connects queue allocation/teardown code to the data-path implementation without exposing internal helper functions.

## Risks
- Prototype changes affect netdev, NAPI, queue-management, and XDP integration at once.
- The header intentionally exposes only a narrow set of functions; adding internal helpers here would enlarge coupling across the driver.

## Test/Build Signals
- Build signal is successful compilation of all call sites against these declarations.
- Runtime signal is correct callback registration for TX, RX, combined NAPI, and XDP transmit paths.
- Teardown testing should confirm callers can flush or empty queues without unresolved ownership assumptions.
