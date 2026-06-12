# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_netdev.h

## Purpose
`bnge_netdev.h` defines the main Linux netdevice data structures and descriptor constants for BNGE. It bridges hardware descriptor layouts, software ring state, NAPI/queue state, VNIC/filter state, statistics memory, doorbell helpers, and public netdev-core functions used by TX/RX, HWRM, link, resource, and memory modules.

## Important APIs/Data Structures
- Descriptor structures include `struct tx_bd`, `struct rx_bd`, and `struct tx_cmp` with embedded hardware bit definitions.
- Software buffer records include `struct bnge_sw_tx_bd`, `struct bnge_sw_rx_bd`, and `struct bnge_sw_rx_agg_bd`.
- Core runtime state is `struct bnge_net`, containing ring sizing, ring arrays, NAPI pointers, VNICs, RSS key state, timers/workqueue, link-request cache, stats memory, and queue stats snapshots.
- Ring state structures include `bnge_cp_ring_info`, `bnge_nq_ring_info`, `bnge_rx_ring_info`, `bnge_tx_ring_info`, and `bnge_napi`.
- VNIC/filter structures include `bnge_vnic_info`, `bnge_filter_base`, `bnge_l2_key`, and `bnge_l2_filter`.
- Public helpers include netdev allocation/free, ring parameter sizing, CP ring ID accessors, RSS table fill, RX buffer allocation, aggregate index search, service work queueing, and hardware mask copying.

## Control Flow
This header has minimal executable logic but defines macros that shape runtime ring indexing and doorbell writes. `RX_RING()`, `RX_IDX()`, `TX_RING()`, `TX_IDX()`, `CP_RING()`, and related masks convert producer/consumer indices into page and descriptor offsets. Doorbell macros compose key, type, ring index, epoch, and toggle fields. `bnge_for_each_napi_tx()` defines iteration over TX rings attached to a NAPI instance.

## Dependencies
- Includes HSI definitions, non-atomic 64-bit IO helpers, refcount/u64 stats, netdev queue APIs, `bnge_db.h`, `bnge_hw_def.h`, and `bnge_link.h`.
- Depends on Linux networking types such as `struct net_device`, `struct napi_struct`, page-pool references, SKBs, queue stats, and DMA mapping types.
- Uses descriptor count constants derived from `BNGE_PAGE_SHIFT` in `bnge_rmem.h`, which is included by many users before or alongside this header.

## Integration Points
- `bnge_netdev.c` owns allocation, initialization, and teardown of nearly every structure declared here.
- `bnge_txrx.c` uses descriptor layouts, ring state, producer/consumer fields, events, and buffer records for packet processing.
- `bnge_hwrm_lib.c` consumes ring, VNIC, filter, and stats structures to build firmware commands.
- `bnge_resc.c` uses ring counts and RSS sizing helpers; `bnge_rmem.c` initializes ring memory from these structures.
- Ettool code uses stats, RSS, and link fields from `bnge_net`.

## Risks
- This header is a broad shared state contract; changing structure fields or ring index macros can break multiple subsystems at once.
- Descriptor counts and maximum page constants vary with `BNGE_PAGE_SHIFT`; ring sizing must stay consistent with firmware and DMA allocation.
- `BNGE_MAX_TXR_PER_NAPI` bounds TX rings per NAPI; traffic-class or shared-channel changes can overrun this if resource math is wrong.
- Doorbell epoch/index macros depend on power-of-two ring masks; invalid ring sizing can generate wrong doorbell values.
- L2 key uses a union of MAC/VLAN and `u32 filter_key`; hash size assumptions depend on structure layout and padding.

## Test/Build Signals
- Build coverage must include netdev, TX/RX, HWRM, resource, link, and memory modules because all share this header.
- Runtime tests should cover ring wraparound, doorbell writes, multi-queue TX/RX, RSS table programming, L2 filter lookup/reference behavior, and queue stats.
- Static analysis should watch for array bounds on `bnapi`, `tx_ring`, `rx_ring`, `l2_filters`, and `fw_rss_cos_lb_ctx`.
- Regression signals include invalid descriptor indexing, incorrect queue-to-NAPI mapping, bad RSS indirection, and queue stat mismatches.
