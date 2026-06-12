# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.c

## Purpose
Implements the T7xx DPMAIF receive path. It allocates and refills normal and fragment BAT buffers, owns PIT rings, parses modem PIT descriptors, assembles SKBs including page fragments, delivers packets through NAPI/GRO-aware callbacks, and releases consumed BAT/PIT entries back to hardware.

## Important APIs/Data Structures
Public functions include `t7xx_dpmaif_rx_buf_alloc`, `t7xx_dpmaif_rx_frag_alloc`, `t7xx_dpmaif_napi_rx_poll`, `t7xx_dpmaif_irq_rx_done`, `t7xx_dpmaif_bat_alloc`, `t7xx_dpmaif_bat_free`, `t7xx_dpmaif_rxq_init`, `t7xx_dpmaif_rxq_free`, `t7xx_dpmaif_bat_rel_wq_alloc`, `t7xx_dpmaif_bat_wq_rel`, `t7xx_dpmaif_rx_stop`, and `t7xx_dpmaif_rx_clear`. Key state includes `struct dpmaif_rx_queue`, `struct dpmaif_bat_request`, `struct dpmaif_bat_skb`, `struct dpmaif_bat_page`, `struct dpmaif_pit`, and `struct dpmaif_cur_rx_skb_info`.

## Control Flow
BAT allocation creates coherent BAT entries plus software SKB/page tracking arrays and bitmaps. Start-time refill populates normal SKBs and fragment pages and sends initial counts through hardware APIs. RX IRQ schedules NAPI after runtime-resuming the device. NAPI disables modem sleep, polls PIT write index, validates PIT sequence, parses message PIT metadata, maps packet-data PIT entries to normal SKBs or fragment pages, assembles complete packets, sets checksum state and T7xx SKB control data, and invokes the network callback. Periodically it queues BAT release work and releases PIT credits. BAT release work runtime-resumes the device, disables sleep, releases masked BAT entries, allocates replacements, and notifies hardware.

## Dependencies
Depends on DPMAIF hardware APIs, DPMAIF descriptor definitions from RX header, T7xx PCI sleep-lock helpers, netdevice fragment allocation, DMA mapping, NAPI/GRO, SKBs, pages, bitmaps, atomics, workqueues, and runtime PM.

## Integration Points
Called by DPMAIF HIF IRQ handling and initialization. It delivers data to T7xx netdev code through `dpmaif_ctrl->callbacks->recv_skb`.

## Risks
RX correctness depends on strict PIT sequence ordering and accurate BAT bitmap release. `t7xx_dpmaif_rx_buf_alloc` error cleanup unmaps by loop index rather than wrapped BAT index, which should be reviewed. Fragment assembly can fail on missing pages or `MAX_SKB_FRAGS`; error payload handling must free partial SKBs. NAPI sleep-lock retry sets `sleep_lock_pending` and reschedules itself; PM ordering bugs can stall RX. `t7xx_dpmaif_bat_free` uses `atomic_dec_and_test`, so initial refcount and shared RX queue references are critical.

## Test/Build Signals
Tests should cover normal packet RX, multi-fragment RX, PIT sequence mismatch, checksum flags, BAT/PIT threshold release, RX stop while NAPI is active, allocation failures, hardware/software index mismatch, runtime PM resume failure, and KASAN checks for BAT wraparound cleanup.
