# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_rx.c

## Purpose
`mlxbf_gige_rx.c` implements receive-side support for the BlueField Gigabit Ethernet driver. It manages MAC receive filters, promiscuous and multicast modes, RX DMA queue initialization/deinitialization, packet completion processing, SKB replenishment, and NAPI polling.

## Important APIs And Data Structures
- Filter APIs: `mlxbf_gige_enable_multicast_rx()`, `mlxbf_gige_disable_multicast_rx()`, `mlxbf_gige_enable_mac_rx_filter()`, `mlxbf_gige_disable_mac_rx_filter()`, `mlxbf_gige_set_mac_rx_filter()`, `mlxbf_gige_get_mac_rx_filter()`, `mlxbf_gige_enable_promisc()`, and `mlxbf_gige_disable_promisc()`.
- Queue lifecycle APIs: `mlxbf_gige_rx_init()` and `mlxbf_gige_rx_deinit()`.
- Packet/NAPI APIs: internal `mlxbf_gige_rx_packet()` and exported `mlxbf_gige_poll()`.
- Uses `priv->rx_wqe_base`, `priv->rx_cqe_base`, `priv->rx_skb[]`, `priv->valid_polarity`, and RX CQE masks.

## Control Flow
RX initialization programs the broadcast filter, allocates coherent RX WQE memory, allocates and DMA maps one SKB per RX entry, writes WQE/CQE base addresses to hardware, initializes CQE valid bits, posts the initial producer index, enables CRC stripping and filter counters, programs queue size, unmasks receive interrupts, and enables RX DMA.

NAPI polling first handles TX completions, then repeatedly calls `mlxbf_gige_rx_packet()` until the budget is exhausted or no packet remains. Packet processing reads the producer index, checks the CQE valid polarity, handles success or error status, allocates a replacement SKB, unmaps the consumed buffer, updates netdev stats, installs the new DMA address, posts the new producer index with a write barrier, toggles valid polarity at ring wrap, and delivers the packet with `netif_receive_skb()`.

Deinit disables RX DMA, unmaps/frees all RX SKBs, frees coherent WQE/CQE memory, clears pointers, and zeroes hardware base registers.

## Dependencies
- SKB, Ethernet, DMA mapping, NAPI, and netdev APIs.
- `mlxbf_gige_alloc_skb()` from main for hardware-safe buffer alignment.
- Register offsets and CQE bit fields from `mlxbf_gige_regs.h` and `mlxbf_gige.h`.

## Integration Points
- `mlxbf_gige_main.c` calls RX init/deinit during open/stop and uses filter helpers for MAC initialization and RX mode changes.
- `mlxbf_gige_intr.c` schedules NAPI on receive interrupts; this file completes NAPI and unmasks RX interrupts.
- TX completion is serviced opportunistically from the same poll loop.

## Risks
- CQE valid-polarity handling must track hardware wrap exactly or packets can be missed or double-processed.
- Replacement SKB allocation failure leaves the current packet unprocessed and can stall receive progress until later polling.
- DMA unmap/replenish ordering depends on the write memory barrier before producer-index update.
- Filter index shifts assume hardware filter-enable bits are laid out relative to `MLXBF_GIGE_CONTROL_EN_SPECIFIC_MAC`.

## Test/Build Signals
- Runtime signals include RX packet/byte stats, error counters for MAC/truncated CQEs, NAPI completion behavior, and receive interrupt masking/unmasking.
- Stress tests should cover ring wrap, allocation failure, promiscuous/multicast toggles, broadcast/local MAC filtering, and repeated open/stop.
- Build coverage comes from the composite driver resolving RX symbols declared in `mlxbf_gige.h`.
