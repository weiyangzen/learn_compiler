# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/usb_sdio.c

## Purpose
`usb_sdio.c` contains helper code shared by MT7663 USB and SDIO transports. It provides the USB/SDIO register map, TXWI/TX status helpers, asynchronous WTBL rate programming, USB DMA scheduler setup, common hardware initialization, and common device registration.

## Important APIs/Data Structures
- `mt7663_usb_sdio_reg_map[]` maps logical register bases to absolute MT7663 USB/SDIO addresses.
- `mt7663_usb_sdio_write_txwi()` reserves USB/SDIO TXD space and writes MT7615 TXWI.
- `mt7663_usb_sdio_set_rates()` programs WTBL rate registers and TSF/rate bookkeeping for a station.
- `mt7663_usb_sdio_rate_work()` drains queued `struct mt7615_wtbl_rate_desc` items under the PM-aware mutex.
- `mt7663_usb_sdio_tx_prepare_skb()`, `mt7663_usb_sdio_tx_complete_skb()`, and `mt7663_usb_sdio_tx_status_data()` are shared mt76 driver callbacks.
- `mt7663u_dma_sched_init()` programs USB DMA scheduler, UDMA, HIF reset, and RX aggregation settings.
- `mt7663_usb_sdio_register_device()` initializes common device state, registers mac80211, queues MCU work, initializes TX power, and debugfs.

## Control Flow
TX preparation selects a WCID, optionally schedules rate probing, registers TX status, pushes a TXD/TXWI before skb data, then applies transport framing: USB prepends a length header and pads to a USB-aligned length plus tail, while SDIO only pads to 4-byte alignment. On padding error, it removes the packet id from the WCID status idr.

Rate work atomically splices pending rate descriptors into a local list, then for each descriptor acquires the MT7615 mutex, writes WTBL rate-control registers, updates station rate-probe state and TSF, releases the mutex, and frees the descriptor.

Common registration initializes device state and hardware, adjusts mac80211 headroom for USB/SDIO TXD and optional USB header, limits max TX fragments when USB scatter-gather is unavailable, registers the mt76 device, reduces max A-MSDU size if needed, queues MCU work, initializes TX power, and initializes debugfs.

## Dependencies
- Includes Linux USB APIs plus `mt7615.h`, `mac.h`, `mcu.h`, and `regs.h`.
- Uses shared mt76 USB/SDIO transport predicates and mt76/mac80211 registration.
- Calls EEPROM, TXWI, station polling, debugfs, and TX power helpers declared in `mt7615.h`.

## Integration Points
- `sdio.c` and `usb.c` install the shared TX callbacks and call `mt7663_usb_sdio_register_device()`.
- `sdio_mcu.c` and `usb_mcu.c` provide transport-specific MCU init queued by this common registration.
- Rate control integrates with `mt7615_mac_set_rates()` and station WTBL state.
- USB DMA scheduler programming depends on UDMA and DMASHDL register definitions in `regs.h`.

## Risks
- TX headroom must be available before `skb_push()` for TXD and USB length headers; registration adjusts `hw->extra_tx_headroom` to support this.
- WTBL rate programming requires `MT_WTBL_UPDATE_BUSY` polling; timeout or wrong station state can leave stale rates.
- The non-SG USB path reduces VHT max MPDU size; missing this would allow frames the transport cannot scatter.
- Rate work descriptors must be freed after processing; list locking must avoid losing queued updates.

## Test/Build Signals
- USB and SDIO traffic should exercise shared TX prepare/complete callbacks.
- Rate-control probing should result in WTBL updates and TX status polling.
- USB without scatter-gather should report reduced max A-MSDU/VHT capability.
- Registration should queue MCU work and initialize debugfs for both transports.
