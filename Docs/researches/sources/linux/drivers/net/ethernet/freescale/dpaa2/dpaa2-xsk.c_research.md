# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-xsk.c

## Purpose
`dpaa2-xsk.c` adds AF_XDP zero-copy support to the DPAA2 Ethernet driver. It maps XSK UMEM pools to DPAA2 receive queues, allocates/recycles XDP buffers through the hardware buffer pool path, wakes XSK TX queues, and transmits XDP frames from userspace rings through DPAA2 frame descriptors.

## Important APIs and Data Structures
- Public entry points are `dpaa2_xsk_setup_pool()`, `dpaa2_xsk_wakeup()`, and `dpaa2_xsk_tx()`.
- The file depends on `struct dpaa2_eth_priv`, channels, FQs, per-queue buffer pools, and FD helpers from `dpaa2-eth.h`.
- AF_XDP integration uses `struct xsk_buff_pool`, XSK pool DMA mapping APIs, `xsk_tx_peek_release_desc_batch()`, `xsk_buff_raw_get_dma()`, `xsk_buff_alloc()`, `xsk_buff_free()`, and `xsk_tx_completed()`.
- XDP/trace integration uses `xdp_return_frame_rx_napi()`, BPF/XDP headers, and XSK tracepoints.
- Hardware queueing uses DPAA2 enqueue APIs and single-buffer frame descriptors compatible with the Ethernet data path.

## Control Flow
- Pool setup validates queue ID and driver state, maps or unmaps the XSK pool for the device, stores it on the target RX queue, and adjusts buffer-pool seeding/refill state around queue enablement.
- Wakeup checks the queue ID and scheduling flags, then schedules the channel/NAPI side that drains the XSK TX ring.
- TX batches descriptors from the AF_XDP TX ring, builds one DPAA2 FD per descriptor using the UMEM DMA address and packet length, enqueues them to hardware, and releases descriptors/completion notifications according to enqueue results.
- Error paths return buffers/descriptors to the proper XDP/XSK owner and avoid advertising completion for frames that never reached hardware.

## Dependencies
- Kernel AF_XDP and XDP APIs from `net/xdp.h` and `net/xdp_sock_drv.h`.
- BPF/XDP trace infrastructure from `linux/filter.h`, `linux/bpf_trace.h`, and compiler annotations.
- Local DPAA2 Ethernet definitions from `dpaa2-eth.h`, including queue/channel state, FQ types, DPBP handling, and frame descriptor helpers.
- DMA mapping support inherited through the DPAA2 Ethernet device and XSK pool DMA APIs.

## Integration Points
- Called from the main DPAA2 Ethernet netdev/XDP setup path when userspace binds an AF_XDP socket to a queue.
- Shares NAPI/channel execution with normal RX/TX processing so XSK wakeups and completions are serialized with the driver datapath.
- Interacts with per-queue hardware buffer pools: enabling zero-copy changes where RX buffers come from and how they are returned.
- Integrates with userspace AF_XDP rings through kernel XSK helpers rather than exposing custom UAPI.

## Risks
- Queue ID validation and queue-to-channel mapping are critical; a wrong mapping can DMA into the wrong UMEM or wake the wrong NAPI instance.
- Pool enable/disable must coordinate with in-flight RX buffers; unmapping UMEM too early risks DMA-after-unmap.
- TX batching must handle partial enqueue failures carefully so XSK descriptors are neither leaked nor completed twice.
- Zero-copy depends on correct headroom, alignment, and DMA address construction for DPAA2 FD requirements.
- The file is tightly coupled to `dpaa2-eth.h` internals, so structural changes in the base Ethernet driver can break XSK behavior without local compiler errors if fields retain types but change meaning.

## Test/Build Signals
- Build requires `CONFIG_XDP_SOCKETS`/AF_XDP-capable kernel networking headers plus the DPAA2 Ethernet driver.
- Compile signals include unresolved XSK helpers if AF_XDP support is disabled or local `dpaa2-eth.h` declarations drift.
- Runtime tests should bind AF_XDP sockets on valid and invalid queues, exercise zero-copy RX/TX, wakeups with empty and populated TX rings, queue teardown while traffic is active, and fallback behavior after partial enqueue failures.
- Packet tests should compare descriptor completion counts, RX buffer refill counts, and absence of DMA mapping warnings under sustained XSK traffic.
