# Research: sources/linux/drivers/net/wireless/realtek/rtw89/pci.c

## Purpose

`pci.c` is the shared Realtek rtw89 PCIe host-interface implementation. It binds the rtw89 core HCI contract to Linux PCI, MMIO, DMA rings, threaded interrupts, NAPI receive processing, firmware-command transport, power-management link policy, and PCI error recovery. The file also contains the AX-generation PCIe implementation and shared helpers that BE-generation code in `pci_be.c` plugs into through callback tables.

The file is not a chip ID table by itself. Probe receives an `rtw89_driver_info` from the PCI device table elsewhere, extracts `info->bus.pci`, and installs the generic `rtw89_pci_ops` into `rtwdev->hci.ops`. From that point most core driver traffic enters this file through HCI callbacks such as `tx_write`, `tx_kick_off`, `start`, `stop`, `pause`, `napi_poll`, `mac_pre_init`, `mac_post_init`, and register read/write operations.

## Important APIs and Data Structures

The main exported entry points are `rtw89_pci_probe()` and `rtw89_pci_remove()`, plus exported PCI helper tables and operations used by chip-specific modules: `rtw89_pci_ch_dma_addr_set`, `rtw89_pci_ch_dma_addr_set_v1`, `rtw89_pci_ch_dma_addr_set_be`, `rtw89_pci_ch_dma_addr_set_be_v1`, `rtw89_bd_ram_table_dual`, `rtw89_bd_ram_table_single`, `rtw89_pci_isr_ax`, and `rtw89_pci_gen_ax`. It also exports helper variants for report parsing, address-info construction, interrupt recognition/enabling, interrupt-mask construction, and LTR programming.

The central runtime object is `struct rtw89_pci`, allocated as `rtwdev->priv` by `rtw89_alloc_ieee80211_hw()`. It stores the `pci_dev`, MMIO mapping, interrupt state, TX and RX ring sets, H2C firmware-command queues, locks, low-power/recovery flags, DAC state, and deferred kick bitmap.

DMA state is split into small ring objects declared in `pci.h`: `struct rtw89_pci_tx_ring` owns one TX DMA BD ring, a TX write-descriptor page ring, busy page list, channel id, tag/stat counters, and free page accounting; `struct rtw89_pci_rx_ring` owns one RX BD ring, mapped RX SKB buffers, partial packet reassembly state, and the expected RX tag. `struct rtw89_pci_dma_ring` records the descriptor memory, descriptor size, DMA address, hardware register addresses, length, host write pointer, and hardware read pointer.

`struct rtw89_pci_info` is the chip-selected static configuration consumed throughout this file. It supplies register addresses/masks, DMA-channel masks, burst/tag/rxbd mode policy, descriptor address table, BD RAM table, RPP format size, interrupt dispatch functions, and generation callbacks. `struct rtw89_pci_gen_def` is the generation vtable. The AX instance is defined here as `rtw89_pci_gen_ax`; BE supplies `rtw89_pci_gen_be` in `pci_be.c`.

The local `static const struct rtw89_hci_ops rtw89_pci_ops` is the outward-facing HCI vtable. It exposes TX submission, queue flush, reset, start/stop/pause, low-power mode switching, MMIO accessors, PCI config read, MAC init/deinit, resource reclaim, LV1 recovery, NAPI polling, interrupt enable/disable, DMA control, BD index clearing, and BDRAM reset.

## Control Flow

Probe flow starts in `rtw89_pci_probe()`: allocate the `rtw89_dev` with PCI private space, attach PCI HCI metadata and RPWM/CPWM addresses, apply global and SSID quirks, initialize the core, enable and claim the PCI device, map BAR 2, configure DMA address masks/DAC, allocate all TX/RX rings, set up chip information, apply basic PCI link config, initialize NAPI, request a threaded IRQ, register the core, and mark probe done. Every failure path unwinds the resources acquired so far.

Removal flow in `rtw89_pci_remove()` reverses probe: free IRQ vectors, deinitialize NAPI, unregister from core/mac80211, free DMA rings and MMIO mapping, disable the PCI device, deinitialize core state, and free the ieee80211 hardware object.

TX flow enters through `rtw89_pci_ops_tx_write()`. It validates that firmware commands use DMA channel 12, takes `trx_lock`, checks for available TXBDs, builds either a normal TX write descriptor page or a firmware-command TXBD, maps the SKB for DMA, fills chip TX descriptors and PCI address-info entries, queues SKBs for completion, advances the host write pointer, and later `rtw89_pci_ops_tx_kick_off()` writes the host index to hardware unless the HCI is paused. Normal TX completions arrive as release-poll packets on RPQ; `rtw89_pci_release_tx_skbs()` parses the RX descriptor, walks RPP records, and `rtw89_pci_release_txwd_skb()` unmaps and reports each SKB to mac80211.

RX flow is NAPI-driven. The IRQ top half disables PCI interrupts and wakes the thread. The threaded handler recognizes and clears chip-specific interrupt status, reports RDU and firmware halt/watchdog conditions, and schedules NAPI when the device is running. `rtw89_pci_napi_poll()` first drains RPQ completion records, then RXQ packets. `rtw89_pci_rxbd_deliver_skbs()` synchronizes a DMA buffer for CPU, validates the RX tag when enabled, queries the chip RX descriptor, allocates or continues an assembled SKB, copies payload segments, returns the descriptor buffer to DMA ownership, advances the RX BD write pointer, and calls `rtw89_core_rx()` when the last segment arrives.

Interrupt control is indirected by `rtw89_pci_info`. The AX and newer variants have separate `recognize_intrs`, `enable_intr`, `disable_intr`, and `config_intr_mask` functions because their interrupt indication registers differ. `rtw89_chip_config_intr_mask()` in the header changes `low_power` and `under_recovery` flags, then calls the selected mask builder. Normal mode enables DMA/RPQ/RX events; low-power mode keeps a reduced wake/RPQ/RX mask; recovery mode limits interrupts to recovery-relevant firmware events.

Initialization control is split into shared HCI setup and generation-specific MAC PCIe setup. `rtw89_pci_ops_mac_pre_init()` dispatches to `gen_def->mac_pre_init`. For AX, this performs PHY/link workarounds, reference-clock calibration hooks, wake control, DMA stop and idle polling, index clearing, PCI mode programming, TRX ring reset, BDRAM reset, firmware-channel-only DMA enablement, and DMA start. `rtw89_pci_ops_mac_post_init_ax()` enables LTR, optionally triggers AX LTR state, configures 8-byte address-info mode on selected chips, enables TX DMA queues, and releases WPDMA/PCIe IO stop bits. Deinit disables wake, LTR, DMA, and indices.

Power and link control flows include `rtw89_pci_basic_cfg()`, which re-applies DAC after resume, disables problematic EQ paths, applies filter-out workarounds, disables PCIe completion timeout, mirrors host CLKREQ/ASPM policy into hardware-specific modules, and enables L1SS when the host capability is active. System suspend/resume handlers adjust reset retention and LDO settings, then resume re-runs `rtw89_pci_basic_cfg()`.

LV1 recovery uses `rtw89_pci_ops_mac_lv1_recovery()`, dispatching step 1 to generation-specific DMA stop/idle polling and step 2 to DMA reset/restart. The PCI error-handler table detaches the net device on error, requests reset, notifies SER on slot reset, and reattaches on resume.

## Dependencies

This file depends on Linux PCI, DMA mapping, SKB, NAPI, IRQ, PM, and mac80211 facilities. It uses `pci_enable_device()`, `pci_iomap()`, `pci_alloc_irq_vectors()`, `devm_request_threaded_irq()`, `dma_alloc_coherent()`, `dma_map_single()`, `napi_schedule()`, and mac80211 TX status reporting.

Within rtw89, it includes and relies on `mac.h`, `pci.h`, `reg.h`, and `ser.h`. Important external helpers include `rtw89_core_init/register/unregister`, `rtw89_core_napi_*`, `rtw89_core_rx()`, `rtw89_core_tx_wait_complete()`, `rtw89_chip_fill_txdesc()`, `rtw89_chip_query_rxdesc()`, `rtw89_mac_ctrl_hci_dma_*()`, `rtw89_ser_notify()`, `rtw89_mac_get_err_status()`, and MMIO wrappers/macros from the shared register layer.

The code depends heavily on `rtwdev->pci_info` being a complete, chip-correct descriptor. Wrong register address sets, channel masks, ring-full semantics, RPP format size, or callback selection will break ring programming and interrupt handling.

## Integration Points

The primary integration point with the rtw89 core is `rtw89_hci_ops`. Core TX, RX, reset, NAPI, power, recovery, and register access all route through the vtable installed during probe.

Chip-specific PCI modules integrate through exported `struct rtw89_pci_gen_def` and `struct rtw89_pci_isr_def` instances, plus the static `rtw89_pci_info` objects compiled in chip files outside this work item. `pci_be.c` supplies BE-generation functions but reuses the shared probe, ring allocation, interrupt thread, NAPI poll, and TX/RX machinery here.

Linux PCI driver registration outside this file calls `rtw89_pci_probe()`/`rtw89_pci_remove()` and may install `rtw89_pm_ops` or `rtw89_pci_err_handler` in the `pci_driver`. Runtime interrupts integrate with Linux through one shared threaded IRQ and with the core through NAPI.

Firmware command transport integrates through DMA channel 12 and `h2c_queue`/`h2c_release_queue`, with special release throttling via `RTW89_PCI_MULTITAG`.

## Risks

Ring accounting is delicate. TX uses one reserved descriptor slot to distinguish full from empty, RX can use either normal or "eq is full" semantics, and hardware read/write indexes are packed into register fields. Off-by-one mistakes or a mismatched `rx_ring_eq_is_full` setting can lose packets or wedge DMA.

DMA lifetime is a high-risk area. SKBs and TXWD pages are mapped/unmapped on different paths: normal RPP release, firmware-command reclaim, reset, pending release, and resource teardown. A missed unmap leaks DMA mappings, while an early unmap can corrupt in-flight traffic.

Interrupt masking intentionally disables interrupts in the top half and re-enables them after NAPI or special low-power/recovery handling. Any path that returns without re-enabling while `running` remains true can stall the device; any premature re-enable can race with ring processing.

Power-management and PHY workarounds are chip- and stepping-specific. `rtw89_pci_basic_cfg()`, ASPM/L1SS/CLKREQ control, and AX workaround helpers write both PCI config space and device-private registers. Incorrect host capability assumptions can cause device loss on some platforms.

The CMAC read retry path writes `R_AX_CK_EN` when it sees dead reads; this is intentional recovery behavior but is risky if used against the wrong address window or during reset.

There is a visible type mismatch risk in PCI AER handlers: `rtw89_pci_io_error_detected()` and `rtw89_pci_io_resume()` treat `pci_get_drvdata()` as `struct net_device *`, while probe stores `rtwdev->hw`. This may be inherited code or an upstream issue, but from this file alone the types do not align.

## Test and Build Signals

Build signals are kernel compile coverage for `drivers/net/wireless/realtek/rtw89/` with PCI support enabled. Important compiler checks include exported symbol consistency with `pci.h`, `BUILD_BUG_ON()` size checks for SKB control blocks and TXBD alignment, and availability of chip-specific `rtw89_pci_info` initializers that reference exported tables.

Runtime signals include successful PCI probe, BAR mapping, DMA mask selection, IRQ allocation, NAPI init, and core registration. Logs to watch include "failed to setup pci resource", "failed to alloc dma tx/rx rings", "failed to request pci irq", "pci ltr set fail", "no available TXBD", RX tag mismatch, RDU/RPQBD full debug output, and DMA idle polling failures.

Functional smoke signals are firmware download over channel 12, normal TX/RX traffic, TX status delivery, suspend/resume without device loss, ASPM/L1SS host policy following, and SER/LV1 recovery completing without stuck DMA.
