# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/pci.c

## Purpose
`pci.c` implements the rtlwifi PCI transport: PCI probe/remove, MMIO access setup, DMA ring allocation, TX/RX path, interrupt handling, ASPM policy, adapter start/stop, power-management wrappers, and the `rtl_pci_ops` transport callback table.

## Important APIs/Data Structures
- `rtl_pci_ops` supplies `adapter_start`, `adapter_stop`, `adapter_tx`, `flush`, `reset_trx_ring`, `waitq_insert`, `disable_aspm`, and `enable_aspm`.
- PCI lifecycle APIs are `rtl_pci_probe()`, `rtl_pci_disconnect()`, `rtl_pci_suspend()`, and `rtl_pci_resume()`.
- Ring helpers operate on `struct rtl8192_tx_ring`, `struct rtl8192_rx_ring`, `struct rtl_tx_desc`, `struct rtl_rx_desc`, and new-flow buffer descriptors from `pci.h`.
- Interrupt path uses `struct rtl_int`, hardware interrupt masks in `cfg->maps`, `_rtl_pci_interrupt()`, `_rtl_pci_tx_isr()`, and `_rtl_pci_rx_interrupt()`.
- ASPM code uses `struct rtl_ps_ctl`, PCIe link-control registers, chipset constants in `struct rtl_pci`, and bridge-vendor detection.

## Control Flow
Probe enables the PCI device, negotiates 64-bit or 32-bit DMA, allocates `ieee80211_hw` with private rtlwifi/PCI storage, maps BAR memory, identifies hardware type and bridge info, installs MMIO handlers, reads EFUSE/EEPROM, initializes software variables, ASPM, mac80211 core state, PCI rings, registers hardware, adds debugfs, initializes rfkill, requests MSI or legacy IRQ, and marks the interface started.

Adapter start resets rings, initializes BT coexistence variables, calls hardware init, programs retry limits, enables interrupts, initializes RX config, marks HAL started, and clears HALT_NIC power-save level. Stop notifies coexistence, marks HAL stopped, disables interrupts, waits for RF changes, disables hardware, powers LED off when firmware is available, and enables ASPM.

TX maps mac80211 packets to hardware queues, prepares management/action frames and PM bits, accounts bytes, fills descriptors through `cfg->ops->fill_tx_desc()`, queues the skb, sets OWN, stops mac80211 queues when descriptors are nearly exhausted, and polls the hardware queue. TX completion unmaps DMA, strips early-mode headers, reports status to mac80211, wakes queues, and can leave LPS on traffic.

RX interrupt handling checks descriptor ownership or new-flow buffer counts, unmaps DMA, queries RX descriptor status, trims/reserves skb data, enqueues C2H firmware packets, filters CRC/hardware errors, updates traffic/LED/scan/beacon/P2P/SW-LPS/peer state, forwards valid frames to mac80211, and replenishes descriptors.

## Dependencies
This file depends on `wifi.h`, `core.h`, `pci.h`, `base.h`, `ps.h`, `efuse.h`, Linux PCI/interrupt/module APIs, mac80211 RX/TX helpers, DMA mapping, tasklets, workqueues, and chip-specific `rtlpriv->cfg->ops`.

## Integration Points
- `core.c` calls into this transport through `rtlpriv->intf_ops`.
- Chip-specific PCI modules call `rtl_pci_probe()` and `rtl_pci_disconnect()` from their own `pci_driver` tables.
- Hardware ops supply descriptor access, interrupt recognition, TX descriptor filling, RX descriptor querying, C2H handling, hardware init/disable, and register maps.
- Power-save code calls transport ASPM and ring-reset operations.

## Risks
- DMA descriptor alignment is required; allocation failures or misalignment return errors and must unwind cleanly.
- Interrupt handling disables/enables interrupts under a spinlock; missed acknowledgments or wrong masks can stall TX/RX.
- New TRX flow is conditional for specific hardware and has separate descriptor semantics, increasing maintenance risk.
- Probe error paths are long; ordering with firmware completion, debugfs, rfkill, IRQ allocation, and mac80211 registration must remain exact.
- ASPM workarounds are chipset/subsystem-specific; enabling ASPM on problematic systems can cause throughput, AER, or lockup issues.

## Test/Build Signals
- Module metadata identifies this as the PCI basic driver and should build with PCI, mac80211, and rtlwifi core enabled.
- Probe success is signaled by `ieee80211_register_hw()`, IRQ registration, rfkill init, debugfs creation, and `RTL_STATUS_INTERFACE_START`.
- Runtime health signals include TX completion interrupts, RX replenishment without RDU/RXFOVW warnings, no DMA mapping errors, and successful suspend/resume callbacks under `CONFIG_PM_SLEEP`.
