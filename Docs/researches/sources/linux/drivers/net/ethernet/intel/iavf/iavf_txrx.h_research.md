# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_txrx.h

## Purpose
`iavf_txrx.h` defines the shared Tx/Rx data-path constants, ring structures, queue statistics, interrupt moderation helpers, RSS defaults, descriptor accounting helpers, and function prototypes used by the IAVF driver data path.

## Important APIs/Data Structures
Important constants include ITR defaults and limits (`IAVF_ITR_DYNAMIC`, `IAVF_ITR_MASK`, `IAVF_ITR_RX_DEF`, `IAVF_ITR_TX_DEF`, `IAVF_MAX_ITR`), interrupt rate limiting macros, RSS default hash configuration masks, descriptor limits (`IAVF_MAX_BUFFER_TXD`, `IAVF_MIN_TX_LEN`, `DESC_NEEDED`), and Tx flag bits such as `IAVF_TX_FLAGS_TSO`, `IAVF_TX_FLAGS_IPV4`, `IAVF_TX_FLAGS_IPV6`, `IAVF_TX_FLAGS_VXLAN_TUNNEL`, and VLAN flags.

Core structures are `struct iavf_tx_buffer`, `struct iavf_queue_stats`, `struct iavf_tx_queue_stats`, `struct iavf_rx_queue_stats`, `struct iavf_ring`, and `struct iavf_ring_container`. `struct iavf_ring` carries descriptor memory, page-pool or DMA device, netdev, Rx fill queue or Tx buffer info, tail pointer, indices, descriptor format, flags, stats, backreferences to VSI and q_vector, partial Rx skb, optional `struct iavf_ptp *ptp`, Rx buffer length, and queue shaper state.

Inline helpers include `iavf_txd_use_count()`, `iavf_xmit_descriptor_count()`, `iavf_maybe_stop_tx()`, `iavf_chk_linearize()`, and `txring_txq()`. Prototypes expose setup/free, NAPI, Tx, Rx allocation, hung detection, and lower-level stop/linearize helpers.

## Control Flow
This header itself has only inline helper flow. Descriptor count helpers estimate how many Tx descriptors an skb needs, including page fragments and hardware alignment limits. `iavf_maybe_stop_tx()` performs the fast-path descriptor availability check before deferring to `__iavf_maybe_stop_tx()`. `iavf_chk_linearize()` decides whether an skb must be linearized before transmit based on hardware scatter-gather limits and TSO-specific constraints.

## Dependencies
The header includes `<linux/net/intel/libie/pctype.h>` for RSS packet type bits and uses many kernel networking types (`sk_buff`, `net_device`, `netdev_queue`, `page_pool`, `napi_struct`, `u64_stats_sync`, `net_shaper`). It depends on descriptor definitions from `iavf_type.h` at inclusion sites and on driver structures such as `struct iavf_vsi`, `struct iavf_q_vector`, and `struct iavf_ptp`.

## Integration Points
`iavf_txrx.c` implements the declared APIs and consumes the structures and flags. Virtchnl queue configuration code sets fields such as `rxdid`, descriptor counts, DMA addresses, queue indices, and VLAN/PTP flags. Interrupt setup and NAPI code use `struct iavf_ring_container` and `iavf_for_each_ring()`. Queue shaper fields integrate with virtchnl queue bandwidth configuration in `iavf_virtchnl.c`.

## Risks
`struct iavf_ring` is cacheline-aligned and performance-critical; adding fields can affect cache layout. Descriptor count calculations must remain conservative or Tx can overrun ring space. Ring flag bits are shared across Tx/Rx behavior, so new flags must avoid collisions and preserve existing meaning. The header exposes assumptions about hardware descriptor and interrupt moderation limits that must match the hardware ABI.

## Test/Build Signals
Compile coverage should catch missing type dependencies and prototype mismatches. Runtime signals include correct Tx queue stop/wake behavior, successful descriptor allocation and cleanup, expected adaptive ITR behavior, working RSS hash masks, and VLAN/PTP flag effects in Tx/Rx paths.
