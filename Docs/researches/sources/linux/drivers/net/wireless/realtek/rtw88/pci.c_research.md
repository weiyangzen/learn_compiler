# Research: sources/linux/drivers/net/wireless/realtek/rtw88/pci.c

## Purpose

This file is the PCI HCI implementation for rtw88. It maps PCI MMIO registers, allocates TX/RX DMA descriptor rings, implements HCI read/write and data-send operations, handles interrupts and NAPI RX polling, manages PCIe link power saving and ASPM quirks, and provides exported PCI probe/remove/shutdown and error-recovery entry points for chip-specific PCI modules.

## Important APIs/Data Structures

- Module parameters `disable_msi` and `disable_aspm` control interrupt vector type and PCIe link power management.
- HCI register accessors `rtw_pci_read8/16/32` and `rtw_pci_write8/16/32` back the generic `rtw_hci_ops` MMIO interface.
- Ring management functions include `rtw_pci_init_tx_ring`, `rtw_pci_init_rx_ring`, `rtw_pci_init_trx_ring`, `rtw_pci_reset_buf_desc`, `rtw_pci_dma_release`, and the free helpers.
- TX paths are `rtw_pci_tx_write_data`, `rtw_pci_tx_write`, `rtw_pci_write_data_rsvd_page`, `rtw_pci_write_data_h2c`, and `rtw_pci_tx_kick_off`.
- RX and IRQ paths are `rtw_pci_interrupt_handler`, `rtw_pci_interrupt_threadfn`, `rtw_pci_irq_recognized`, `rtw_pci_tx_isr`, `rtw_pci_rx_isr`, `rtw_pci_rx_napi`, and `rtw_pci_napi_poll`.
- PCIe configuration helpers include DBI/MDIO accessors, CLKREQ/ASPM setters, `rtw_pci_link_ps`, `rtw_pci_link_cfg`, `rtw_pci_interface_cfg`, and `rtw_pci_phy_cfg`.
- Public exported entry points are `rtw_pm_ops`, `rtw_pci_err_handler`, `rtw_pci_probe`, `rtw_pci_remove`, and `rtw_pci_shutdown`.

## Control Flow

- `rtw_pci_probe()` allocates `ieee80211_hw` large enough for `struct rtw_dev` plus `struct rtw_pci`, sets the chip descriptor and PCI HCI ops, applies DMI quirks, initializes the core, claims the PCI device, maps BAR 2, allocates rings, initializes NAPI, sets up chip info and PCI PHY, registers mac80211 hardware, and requests a threaded IRQ.
- Start/stop is mediated by HCI ops. `rtw_pci_start()` enables NAPI, marks the interface running, and unmasks interrupts. `rtw_pci_stop()` disables interrupts, synchronizes the IRQ, stops NAPI, and releases pending DMA SKBs while holding the PCI IRQ lock.
- TX maps an SKB for DMA, prepends the packet descriptor, fills the PCI buffer descriptor, queues the SKB on the matching ring, advances the software write pointer, and later kicks hardware by writing the queue index register. TX completion interrupts reclaim DMA mappings, wake stopped mac80211 queues, and either enqueue TX status reports or synthesize ACK status.
- RX interrupts schedule NAPI. `rtw_pci_rx_napi()` reads the hardware write pointer, syncs each DMA buffer for CPU, parses the RX descriptor, copies the frame into a new SKB, routes C2H packets to firmware handling or 802.11 frames to mac80211, then re-syncs and rewrites the RX descriptor for device ownership.
- PCIe link power save uses a usage counter and host link-control capability bits. L1/CLKREQ hardware modules are enabled only after host capability checks and may be disabled by module parameter or DMI quirk.
- Remove reverses the probe path: unregister mac80211, disable interrupts, tear down NAPI/rings/MMIO/PCI claim/IRQ/core, and free `ieee80211_hw`.

## Dependencies

- Linux PCI, DMI, IRQ, DMA mapping, NAPI/netdevice, SKB, and mac80211 APIs.
- rtw88 core/HCI contracts from `main.h` and `pci.h`, plus register definitions, TX descriptor construction, RX descriptor parsing, firmware/C2H handling, power-save hooks, debug logging, and MAC helpers.
- Chip-specific descriptor sizes and interface tables come from `rtwdev->chip`.

## Integration Points

- The static `rtw_pci_ops` table is the bridge consumed by core/HCI helpers. It supplies MMIO access, TX write/kick/flush, HCI setup/start/stop, deep/link PS, interface config, firmware page writes, reserved-page writes, and H2C writes.
- Chip-specific PCI ID modules call `rtw_pci_probe()` with their `struct rtw_chip_info` in `id->driver_data`.
- Firmware integration appears in H2C queue writes, C2H interrupt handling, and optional `FW_FEATURE_TX_WAKE` behavior for deep power save.
- mac80211 integration occurs through TX queue stop/wake, `ieee80211_tx_status_irqsafe()`, and `ieee80211_rx_napi()`.
- PCI error recovery calls `rtw_fw_recovery()` from slot reset and uses the exported `rtw_pci_err_handler`.

## Risks

- DMA descriptor ownership is delicate. TX has no clean rollback after successful DMA mapping and descriptor publication; ordering around locks, queueing, and write pointer updates must remain consistent.
- RX copies out of a reusable DMA buffer, then immediately re-arms the original buffer. Missing sync/unmap or descriptor rewrite mistakes can cause stale frames or DMA corruption.
- Interrupt masking is intentionally split between `hwirq_lock` and `irq_lock`; enabling interrupts while NAPI is still polling can lose RX work or create storms.
- Deep PS entry is blocked if normal TX rings still hold SKBs unless firmware supports TX wake. Wrong queue accounting can enter power save during active DMA.
- ASPM and CLKREQ are platform-sensitive. This file already contains module/DMI escape hatches and a special Intel bridge workaround for 8821CE RX polling.
- Probe unwind has many staged resources; changing order can leak IRQs, NAPI netdevs, DMA rings, BAR mappings, or mac80211 hardware.

## Test/Build Signals

- Build signal: the file must satisfy `struct rtw_hci_ops` and export PCI entry points for chip-specific modules.
- Probe signal: successful PCI enable, BAR mapping, ring allocation, NAPI init, chip info setup, hardware registration, and IRQ request are the main sanity markers.
- Runtime signal: TX completion interrupts reclaim SKBs and wake queues; RX NAPI feeds mac80211; C2H interrupts reach firmware handling; H2C queue completions appear on 3081-class chips.
- Failure signal: `pci bus timeout, check dma status`, descriptor dequeue errors, IRQ allocation failures, DBI/MDIO warnings, ASPM read errors, and ring allocation errors mark the major fault paths.
