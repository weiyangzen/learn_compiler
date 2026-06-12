# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_txrx.h

## Purpose

`i40e_txrx.h` defines the public Tx/Rx ring contract for the i40e driver. It collects interrupt-throttling constants, RSS defaults, Rx buffer sizing rules, descriptor accounting helpers, Tx flag definitions, ring software state, statistics structures, and prototypes for the data-plane functions implemented in `i40e_txrx.c` and related files.

## Important APIs/Data Structures

- Interrupt moderation definitions include `I40E_ITR_DYNAMIC`, `I40E_ITR_MASK`, `I40E_MIN_ITR`, `I40E_ITR_20K`, `I40E_ITR_8K`, `I40E_MAX_ITR`, `ITR_TO_REG()`, `ITR_REG_ALIGN()`, `ITR_IS_DYNAMIC()`, and defaults for Rx and Tx ITR.
- `i40e_intrl_usec_to_reg()` converts interrupt rate-limit microseconds into the register format with the enable bit.
- `enum i40e_dyn_idx` defines hardware ITR indexes: Rx on `I40E_IDX_ITR0`, Tx on `I40E_IDX_ITR1`, software on `I40E_IDX_ITR2`, and `I40E_ITR_NONE` for no update.
- RSS defaults are represented by `I40E_DEFAULT_RSS_HASHCFG`, `I40E_DEFAULT_RSS_HASHCFG_EXPANDED`, and `i40e_pf_get_default_rss_hashcfg()`, keyed by packet-type capability bits.
- Rx buffer sizing and padding helpers include `I40E_RXBUFFER_*`, `I40E_RX_HDR_SIZE`, `I40E_RX_DMA_ATTR`, `I40E_2K_TOO_SMALL_WITH_PADDING`, `i40e_compute_pad()`, `i40e_skb_pad()`, `I40E_SKB_PAD`, and `i40e_rx_pg_order()`.
- `i40e_test_staterr()` tests Rx descriptor status/error bits directly from `status_error_len`.
- Tx sizing helpers include `I40E_MAX_BUFFER_TXD`, `I40E_MIN_TX_LEN`, `I40E_MAX_DATA_PER_TXD`, `I40E_MAX_DATA_PER_TXD_ALIGNED`, `i40e_txd_use_count()`, `DESC_NEEDED`, `i40e_xmit_descriptor_count()`, `i40e_maybe_stop_tx()`, and `i40e_chk_linearize()`.
- `struct i40e_tx_buffer` records the skb/XDP/raw buffer, byte count, GSO segments, DMA address/length, Tx flags, and completion descriptor.
- `struct i40e_rx_buffer` records DMA address, page, page offset, page reference bias, and page count snapshot.
- `struct i40e_ring` is the core per-queue object, holding descriptor memory, software buffer arrays, XDP program and XDP Rx queue info, queue indexes, tail register, ring indexes, interrupt settings, ATR state, flags, stats, VSI/q_vector backreferences, channel and XSK pool pointers.
- `struct i40e_ring_container` groups rings per q_vector direction and tracks adaptive ITR statistics.

## Control Flow

- Transmit paths use `i40e_xmit_descriptor_count()` to estimate descriptor needs from the skb head and fragments, then `i40e_maybe_stop_tx()` to perform a fast unused-descriptor check before calling the slower queue-stop path in `__i40e_maybe_stop_tx()`.
- `i40e_chk_linearize()` performs a fast gather-limit check and delegates GSO edge cases to `__i40e_chk_linearize()` only when descriptor usage approaches the eight-buffer hardware limit.
- Rx refill and clean paths use `I40E_RX_NEXT_DESC()` and `i40e_rx_pg_order()`/`i40e_rx_pg_size()` to wrap ring indexes and choose page allocation order.
- Ring feature checks such as `ring_uses_build_skb()` and `ring_is_xdp()` use `struct i40e_ring.flags`, while setters mark build-SKB and XDP Tx-ring modes during setup elsewhere.
- The public prototypes in the header define the handoff from device setup, NAPI, netdev transmit, XDP transmit, and resource teardown into the Tx/Rx implementation file.

## Dependencies

- Includes `<linux/net/intel/libie/pctype.h>` for packet-type bits used in RSS masks.
- Includes `<net/xdp.h>` for XDP buffer/frame types embedded in ring declarations and function prototypes.
- Includes `i40e_type.h` for descriptor layouts, hardware capability bits, and `I40E_DESC_UNUSED()`.
- Uses kernel networking types such as `struct sk_buff`, `struct net_device`, `struct netdev_queue`, `skb_frag_t`, `u64_stats_sync`, DMA unmap metadata macros, and page/SKB padding helpers.

## Integration Points

- The header is consumed by i40e setup, interrupt, netdev, XDP, ethtool, and AF_XDP code that needs ring layout or Tx/Rx entry points.
- `struct i40e_ring` links the data plane to `struct i40e_vsi`, `struct i40e_q_vector`, netdev queues, MMIO tail registers, XDP Rx queue registration, and XSK pools.
- RSS default macros integrate device capability discovery with packet-type hash enablement.
- ITR constants and `struct i40e_ring_container` integrate ring statistics with interrupt reprogramming in the NAPI path.
- Tx flags are the compact contract between VLAN preparation, checksum offload, TSO, timestamping, Flow Director ATR, tunnel offload, and final descriptor construction.

## Risks

- `struct i40e_ring` layout is shared broadly; changing fields or flag meanings can break setup, cleanup, XDP, interrupt, and statistics code at once.
- Descriptor count estimation must remain conservative. Underestimation can overrun the ring; overestimation can stop queues unnecessarily.
- Rx padding and page-order calculations are sensitive to `PAGE_SIZE`, `NET_IP_ALIGN`, cacheline assumptions, and `skb_shared_info` overhead.
- `I40E_DESC_UNUSED()` assumes standard circular-ring producer/consumer semantics with one descriptor left unused; consumers must not reinterpret its result as total capacity.
- Ring flags share one `u16` namespace for Tx and Rx behavior, so new flags must avoid collisions and direction confusion.
- `I40E_ITR_NONE` is a hardware control value, not a valid ITR register index; using it as an array index would be invalid.

## Test/Build Signals

- Build should catch prototype drift between this header and `i40e_txrx.c`, especially for XDP, NAPI, and queue-selection entry points.
- Traffic tests should watch for Tx queue stop/wake correctness, descriptor exhaustion behavior, and linearization counters.
- Rx tests across standard, jumbo, and different `PAGE_SIZE` builds are useful for validating buffer sizing and build-SKB selection.
- Interrupt moderation behavior can be checked through expected Rx/Tx ITR defaults and adaptive updates during low-latency and bulk traffic.
- XDP build/runtime checks should validate that XDP ring flags, xdp_rxq state, and XSK pool members are initialized and consumed consistently.
