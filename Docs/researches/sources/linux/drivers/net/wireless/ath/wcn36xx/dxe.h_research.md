# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/dxe.h

## Purpose

`dxe.h` defines the host-side contract for the WCN36xx DXE DMA engine. It supplies register offsets, descriptor control bits, default channel control words, channel identifiers, descriptor counts, descriptor/control-block data structures, and function prototypes used by the implementation that moves frames between host memory and the firmware/BMU queues.

## Important APIs/Data Structures

- `WCN36xx_DXE_CTRL_*` and `WCN36xx_DXE_CH_CTRL_*` bit macros describe descriptor-level and channel-level DMA control fields such as valid, end-of-packet, queue source/destination, PDU release, interrupt, endian, transfer type, threshold, priority, and channel stop/abort.
- `WCN36XX_DXE_CTRL_TX_L`, `WCN36XX_DXE_CTRL_TX_H`, `WCN36XX_DXE_CTRL_RX_L`, `WCN36XX_DXE_CTRL_RX_H`, plus the `_BD` and `_SKB` variants, are prebuilt descriptor control templates for low/high priority transmit and receive paths.
- `WCN36XX_DXE_CH_DEFAULT_CTL_*` defines default hardware channel control values for the four active DMA channels.
- Register macros such as `WCN36XX_DXE_REG_CH_EN`, `WCN36XX_DXE_INT_SRC_RAW_REG`, `WCN36XX_DXE_CH_NEXT_DESC_ADDR_*`, `WCN36XX_DXE_REG_CTL_*`, and `WCN36XX_DXE_0_CH*_STATUS` encode MMIO offsets into the DXE block.
- `enum wcn36xx_dxe_ch_type` names the four logical channels: TX low, TX high, RX low, and RX high.
- `enum wcn36xx_dxe_ch_desc_num` fixes ring sizes: TX low 128, TX high 10, RX low 512, RX high 40.
- `struct wcn36xx_dxe_desc` is the packed hardware descriptor containing control, frame length, low/high source/destination addresses, and next descriptor pointers.
- `struct wcn36xx_dxe_ctl` wraps a descriptor with software ring links, descriptor physical address, SKB, and buffer-descriptor DMA memory.
- `struct wcn36xx_dxe_ch` describes a DMA channel, including ring head/tail, channel type, descriptor allocation, workqueue ID, control templates, and MMIO control addresses.
- `struct wcn36xx_dxe_mem_pool` describes reusable DMA memory for BD headers.
- Public prototypes include memory-pool lifecycle, control-block lifecycle, DXE init/deinit, channel init, RX frame processing, TX frame submission, TX flush, and TX ack indication.

## Control Flow

This header has no executable control flow, but it defines the flow expected by the DXE implementation. Startup allocates BD memory pools, allocates descriptor/control block rings, initializes DXE hardware and channels, and then uses `wcn36xx_dxe_tx_frame()` for outgoing frames and `wcn36xx_dxe_rx_frame()` for receive processing. Shutdown reverses the allocation and hardware setup through deinit/free helpers. Descriptor rings are advanced through `head_blk_ctl` and `tail_blk_ctl`, guarded by per-channel spinlocks.

## Dependencies

- Includes `wcn36xx.h` for the driver-private `struct wcn36xx`, Linux kernel types, and likely SKB/DMA dependencies included transitively.
- Depends on Linux bit helpers such as `BIT()` and `GENMASK()`.
- Uses `struct sk_buff`, `dma_addr_t`, and `spinlock_t` from kernel networking/DMA primitives.
- Forward-declares `struct wcn36xx_tx_bd` and `struct wcn36xx_vif`, linking DXE descriptors to TX metadata and virtual-interface state.

## Integration Points

- `main.c` calls DXE lifecycle helpers during mac80211 start/stop and uses `wcn36xx_dxe_tx_flush()` from the flush callback.
- The TX path reaches `wcn36xx_dxe_tx_frame()` through the driver's transmit helpers declared elsewhere.
- The RX interrupt path uses `wcn36xx_dxe_rx_frame()` to harvest DMA-completed SKBs.
- The SMD/HAL path provides firmware/BMU queue semantics that match the workqueue and descriptor control values defined here.
- Platform resource setup in `main.c` maps the DXE MMIO region; these register offsets are applied relative to that mapping.

## Risks

- Register offsets and bit layouts are hardware ABI. A wrong bit, priority, threshold, queue ID, or endian setting can hang DMA, corrupt packets, or break only one hardware revision.
- `WCN36XX_DXE_WQ_TX_L/H(wcn)` are explicitly marked TODO and are hard-coded by `is_pronto_v3`, so additional hardware revisions may require different workqueue IDs.
- Descriptor counts and packet size constants define ring capacity and buffer assumptions; changing them affects DMA memory pressure, latency, and overflow behavior.
- Packed descriptors must match firmware/hardware layout exactly. Natural C alignment or type changes would be unsafe.
- Ring pointer concurrency depends on the channel spinlock discipline in the implementation; misuse can race interrupt and TX contexts.

## Test/Build Signals

- Build signals: successful compilation of DXE implementation users, no unresolved prototypes, and no struct layout/type errors against kernel DMA and networking APIs.
- Runtime signals: successful `wcn36xx_start()` DXE initialization, no DMA channel error interrupts, TX completion/ack indications, RX frame delivery, and successful flush during mac80211 queue draining.
- Hardware smoke tests should cover association, traffic in both directions, high/low priority queues, suspend/resume or stop/start, and error-free unload.
