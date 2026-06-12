# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac.h

## Purpose
`mt76_connac.h` is the shared Connac-family support header used by MT7615/MT7663 and newer MediaTek mt76 drivers. It defines packet types, scan limits, TX descriptor sizes, PM/coredump state, TXP layouts, chip predicates, common inline helpers, and prototypes for Connac TX/RX/PM/radiotap helpers.

## Important APIs/Data Structures
- `enum rx_pkt_type` names firmware/RX packet classes such as normal RX, TX status, RX events, and firmware monitor packets.
- `struct mt76_connac_pm` tracks runtime PM state, pending per-AC skb queues, wake/sleep work, wake reference count, idle timeout, and awake/doze statistics.
- `struct mt76_connac_coredump` stores firmware coredump message state.
- `struct mt76_connac_fw_txp`, `mt76_connac_hw_txp`, and `mt76_connac_txp_common` describe firmware and hardware TX packet pointer formats.
- Chip predicates such as `is_mt7615()`, `is_mt7663()`, `is_connac2()`, `is_mt799x()`, and `is_mt76_fw_txp()` centralize chip behavior decisions.
- Inline helpers map channel width, LMAC queue order, TXWI-to-TXP pointer, SPE index, IRQ enable, PM references, PM skip logic, and PM-aware mutex acquire/release.
- Prototypes expose Connac PM, TX queue, TXP, TX completion, TXWI, TX status, radiotap, RX rate, header translation, aggregation, and token cleanup helpers.

## Control Flow
This header contributes inline control flow for PM and IRQ handling. PM ref refuses new references when the phy is already in PM state, otherwise increments the wake count. PM unref updates last activity and schedules power-save work when the last reference drops and MCU is running. Mutex acquire locks mt76 and wakes the device; release schedules power save and unlocks. `mt76_connac_irq_enable()` updates the IRQ mask and schedules the irq tasklet.

## Dependencies
- Includes `mt76.h` and depends on mac80211, sk_buff, workqueue, waitqueue, and mt76 core types.
- Function prototypes are implemented primarily in `mt76_connac_mac.c` and related MCU files outside this header.
- MT7615 files use its chip predicates, TXP structures, PM helpers, and exported TX completion helpers.

## Integration Points
- `mt7615.h` embeds `struct mt76_connac_pm` and `struct mt76_connac_coredump` in `struct mt7615_dev`.
- `pci_mac.c` uses `mt76_connac_txp_common`, `mt76_connac_write_hw_txp()`, and TX completion/token helpers.
- SDIO/PCI suspend paths call `mt76_connac_pm_wake()` and HIF suspend helpers.
- RX paths in newer drivers use Connac2/3 radiotap and rate helpers declared here.

## Risks
- Chip predicates encode policy by PCI/USB chip id; missing a new id can choose the wrong TXP, register, or PM behavior.
- PM inline helpers manipulate shared state under spinlocks and mutexes; misuse can deadlock or sleep with wrong locks held.
- TXP layout structures are DMA/firmware ABI. Field order, endian types, and alignment must remain stable.
- `mt76_connac_mutex_acquire()` ignores the return value of `mt76_connac_pm_wake()`, so callers may proceed after wake timeout unless they explicitly wake first.

## Test/Build Signals
- Build coverage across MT7615, MT7663, Connac2, and Connac3 drivers is needed because this header spans chip families.
- Runtime signals include correct PM wake/sleep transitions, no stuck pending TX skb queues, correct TX completion/unmap behavior, and matching radiotap output.
- Static analysis should check locking annotations on mutex acquire/release helpers.
