# Research: sources/linux/drivers/net/wireless/realtek/rtw88/pci.h

## Purpose

This header defines the PCI-specific register map, interrupt bits, descriptor-ring structures, PCI private state, helper functions, and exported entry points used by the rtw88 PCI implementation and chip-specific PCI modules.

## Important APIs/Data Structures

- Descriptor sizing and buffer constants include `RTK_DEFAULT_TX_DESC_NUM`, `RTK_BEQ_TX_DESC_NUM`, `RTK_MAX_RX_DESC_NUM`, and `RTK_PCI_RX_BUF_SIZE`.
- Register definitions cover PCI control, DBI/MDIO access, CLKREQ/ASPM link config, TX/RX descriptor base/count/index registers, interrupt mask/status registers, and H2C queue clearing.
- Interrupt masks define TX completion, RX completion, C2H, overflow/error, beacon, timer, and H2C-done bits across HIMR/HISR groups.
- Ring structures are `struct rtw_pci_ring`, `struct rtw_pci_tx_ring`, `struct rtw_pci_rx_ring`, `struct rtw_pci_tx_buffer_desc`, `struct rtw_pci_rx_buffer_desc`, and `struct rtw_pci_tx_data`.
- `struct rtw_pci` stores the PCI device, interrupt locks/masks/state, dummy NAPI netdev, RX tag, TX/RX rings, link power state, flags, and MMIO mapping.
- Public declarations expose `rtw_pm_ops`, `rtw_pci_err_handler`, `rtw_pci_probe`, `rtw_pci_remove`, and `rtw_pci_shutdown`.
- Inline helpers implement ring availability, per-queue descriptor count selection, SKB private TX data access, and TX buffer descriptor lookup.

## Control Flow

- The header has no standalone execution, but its constants determine how `pci.c` programs descriptor base/count/index registers and interprets interrupt status.
- `avail_desc()` enforces the ring convention that one descriptor slot remains unused so full and empty states are distinguishable.
- `max_num_of_tx_queue()` gives BE queue extra depth, limits BCN to one reserved-page descriptor, and uses a default depth for other queues.
- `rtw_pci_get_tx_data()` overlays `struct rtw_pci_tx_data` into `ieee80211_tx_info::status_driver_data`; TX submit stores DMA/SN there and TX completion retrieves it.
- `get_tx_buffer_desc()` computes the descriptor address from ring head, write pointer, and descriptor size.

## Dependencies

- Includes `main.h`, so all PCI state is tied to the common rtw88 device, queue, and chip contracts.
- Depends on Linux SKB/mac80211 control buffer layout for `IEEE80211_SKB_CB()`.
- Register constants and descriptor structures are consumed directly by `pci.c` MMIO and DMA code.

## Integration Points

- Chip-specific PCI modules include this header to register PCI IDs against `rtw_pci_probe/remove/shutdown` and the exported PM/error handlers.
- Generic HCI code reaches PCI-private state by casting `rtwdev->priv` to `struct rtw_pci`, whose layout is defined here.
- TX/RX descriptor fields are the hardware-visible DMA contract between the driver and PCI device.
- Interrupt bit definitions are the local vocabulary for HIMR/HISR programming and threaded IRQ dispatch.

## Risks

- Descriptor structs are hardware ABI. Field order, width, and endianness must not change without matching hardware documentation and all users.
- Ring size constants and `TRX_BD_IDX_MASK` must agree; `pci.c` rejects TX rings larger than the hardware index mask.
- `rtw_pci_get_tx_data()` relies on a `BUILD_BUG_ON` to keep private TX metadata within mac80211 status storage. Growing that struct can break compilation or corrupt status data if unchecked.
- `struct rtw_pci` is stored in `rtw_dev::priv`; alignment and allocation size in probe must match this definition.
- Register constants are numerous and similar. A wrong TXBD index/base register maps a queue to the wrong DMA ring.

## Test/Build Signals

- Build signal: `BUILD_BUG_ON` in `rtw_pci_get_tx_data()` catches oversized TX private metadata.
- Probe signal: if descriptor constants or ring structs mismatch hardware expectations, failures appear during ring reset, DMA timeout warnings, missing TX completions, or RX starvation.
- Runtime signal: queue stop/wake behavior, H2C completion, and RX tag sequencing exercise the helper contracts.
- Failure signal: hardware index mismatches, invalid descriptor counts, and unclaimed interrupts are strong indicators of this header/register map being inconsistent with the device.
