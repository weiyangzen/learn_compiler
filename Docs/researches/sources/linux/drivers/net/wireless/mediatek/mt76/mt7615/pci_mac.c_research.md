# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/pci_mac.c

## Purpose
`pci_mac.c` provides PCI/MMIO-specific TX preparation, DMA reset, and MCU-triggered MAC reset recovery for MT7615-family devices. It bridges mt76 TX queues to MT7615 TXWI/TXP descriptors and implements the reset handshake with firmware when PDMA must be stopped and restarted.

## Important APIs/Data Structures
- `mt7615_write_fw_txp()` builds firmware TXP metadata for MT7615 firmware-assisted TX packet parsing.
- `mt7615_tx_prepare_skb()` is the mt76 `tx_prepare_skb` callback for MMIO devices.
- `mt7615_dma_reset()` disables DMA, cleans TX/MCU/RX queues, checks TX status, and restarts DMA.
- `mt7615_hif_int_event_trigger()` writes MCU interrupt event registers and toggles MT7622 HIF interrupt if needed.
- `mt7615_mac_reset_work()` coordinates full MAC/PDMA reset recovery after MCU stop/reset state bits.

## Control Flow
TX preparation selects the WCID, updates probe rates when rate control probing is requested, allocates a token, registers the skb for TX status, writes the hardware TXWI, and then fills either firmware TXP (`is_mt7615`) or shared hardware TXP (`mt76_connac_write_hw_txp`). Ownership of the skb moves to the TX token cache by clearing `tx_info->skb`.

DMA reset clears WPDMA enable/writeback bits, waits briefly, cleans all data and MCU TX queues, resets RX queues, flushes TX status, then calls `mt7615_dma_start()`.

Reset work only proceeds when `MT_MCU_CMD_STOP_PDMA` is set. It stops mac80211 queues, marks reset states, cancels MAC/ROC work, drains TX scheduling, disables workers/NAPI, acquires the PM-aware mutex, signals firmware that PDMA stopped, waits for reset done, resets DMA and tokens, signals PDMA init, clears reset bits, reenables workers/NAPI, wakes queues, signals reset done, waits for normal state, updates beacons, releases the mutex, and requeues MAC work.

## Dependencies
- Includes `mt7615.h`, shared `dma.h`, and `mac.h`.
- Uses Connac TXP structures from `mt76_connac.h` and descriptor constants from `mt76_connac2_mac.h`.
- Relies on reset state bits and WPDMA registers from `regs.h`.

## Integration Points
- `mmio.c` installs `mt7615_tx_prepare_skb()` as the MMIO TX callback and queues `mt7615_mac_reset_work()` on MCU error interrupts.
- `pci.c` calls `mt7615_dma_reset()` during suspend.
- Beacon update iterates active interfaces on both primary and ext phys and calls MCU beacon offload through `mt7615_mcu_add_beacon()`.
- Token cleanup integrates with shared Connac TX token lifetime handling.

## Risks
- TX token allocation failure must prevent skb ownership leaks; later failures after token allocation require careful token cleanup in lower layers.
- Reset sequencing has many concurrency edges: mac80211 queues, mt76 worker, NAPI, MCU waiters, ROC timers, and ext phy MAC work all interact.
- Reset waits are bounded by `MT7615_RESET_TIMEOUT`; timeout leaves partial recovery state.
- Firmware TXP path mutates DMA buffer lengths and skip-unmap flags; mistakes can corrupt DMA unmap behavior.

## Test/Build Signals
- TX traffic with normal, management, multicast, and rate-control probe frames exercises TXWI/TXP setup.
- Firmware error/reset injection should show queues stop and resume, tokens reinitialize, beacons return, and MAC work reschedules.
- Suspend/resume should validate `mt7615_dma_reset()` does not leak or double-complete TX status.
