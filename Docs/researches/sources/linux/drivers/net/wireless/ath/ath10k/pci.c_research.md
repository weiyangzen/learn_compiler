# Research: sources/linux/drivers/net/wireless/ath/ath10k/pci.c

## Purpose

`pci.c` implements ath10k support for Qualcomm Atheros PCIe and related AHB WLAN devices. It owns PCI probe/remove, BAR claiming, interrupt setup, PCI power-save wake/sleep, copy-engine pipe configuration, BMI and diagnostic CE transfers, firmware bootstrap, reset sequences, NAPI/interrupt servicing, crash dumps, EEPROM calibration fetch, suspend/resume, and module registration.

## Important APIs/Data Structures

- Module parameters `irq_mode` and `reset_mode` constrain interrupt selection and cold-reset fallback.
- `ath10k_pci_id_table` lists supported PCI device ids; `ath10k_pci_supp_chips` validates device id plus chip revision.
- `pci_host_ce_config_wlan`, `pci_target_ce_config_wlan`, and `pci_target_service_to_ce_map_wlan` define host CE attributes, firmware CE pipe config, and HTC service-to-CE routing.
- `ath10k_pci_hif_ops` exports the PCI implementation of ath10k HIF operations including SG TX, diag read/write, BMI exchange, start/stop, service mapping, power up/down, MMIO, suspend/resume, and EEPROM calibration.
- `ath10k_pci_bus_ops` exposes bus read/write and bank-count helpers to CE code.
- Key public functions include `ath10k_pci_init_config()`, `ath10k_pci_alloc_pipes()`, `ath10k_pci_init_pipes()`, `ath10k_pci_rx_post()`, `ath10k_pci_hif_tx_sg()`, `ath10k_pci_hif_exchange_bmi_msg()`, `ath10k_pci_wait_for_target_init()`, `ath10k_pci_setup_resource()`, and `ath10k_pci_release_resource()`.

## Control Flow

Probe maps a PCI device id to hardware revision, power-save policy, reset functions, and target-address conversion. It creates ath10k core state, initializes PCI-private fields, sets CE bus ops, prepares resources and CE pipes, claims BAR0 and DMA, wakes the device, disables stale interrupts, initializes IRQ mode, requests the IRQ, validates chip id, resets the chip, then registers ath10k core. Power-up later disables PCIe ASPM, performs the configured chip reset, initializes CE pipes, writes CE and service maps into firmware target memory through diagnostic access, sets early allocation and option flags, and wakes the target CPU.

Runtime TX enters through `ath10k_pci_hif_tx_sg()`, which checks CE ring capacity, queues gather segments under `ce_lock`, and rolls back on error. Runtime RX is driven by interrupts into `ath10k_pci_interrupt_handler()`, which wakes the device, masks/clears interrupts, and schedules NAPI. `ath10k_pci_napi_poll()` handles firmware crash indications, services CE engines, completes HTT TX/RX work, and unmasks interrupts when the budget is not exhausted. CE callbacks deliver HTC, HTT, and pktlog frames to upper layers and replenish RX buffers.

BMI exchange allocates DMA-safe request/response buffers, posts response buffers when needed, sends the request on BMI CE pipes, polls completions until timeout, and copies the response back. Diagnostic memory access uses CE7 with DMA bounce buffers, target CPU to CE address conversion, send/receive completion polling, and chunking by `DIAG_TRANSFER_LIMIT`.

Stop/remove disables and synchronizes interrupts, disables NAPI, cancels dump work, performs a safe reset to stop device DMA, flushes RX retry and residual buffers, releases IRQs and resources, sleeps the device, releases PCI BAR/device ownership, and destroys ath10k core. Module init registers the PCI driver and AHB support; module exit unregisters both.

## Dependencies

This file depends on Linux PCI, module, interrupt, spinlock, bitops, DMA, NAPI, timer, and power-management APIs. Internal dependencies include `core.h`, `debug.h`, `coredump.h`, `targaddrs.h`, `bmi.h`, `hif.h`, `htc.h`, `ce.h`, and `pci.h`. It relies on firmware host-interest addresses, hardware register macros, CE operations, HTT/HTC completion handlers, ath10k core registration/recovery, and coredump memory-layout definitions.

## Integration Points

The implementation is the bus/HIF provider for ath10k PCI hardware. It feeds CE callbacks into HTC and HTT, exposes firmware memory access to BMI and core bootstrap, reports firmware crashes through ath10k coredump/recovery, and uses mac80211-facing core NAPI hooks through `ath10k_core_napi_enable()` and `ath10k_core_napi_sync_disable()`. It also co-registers AHB support from the same module and embeds AHB-private storage after PCI-private state.

## Risks

PCI power-save is delicate: most MMIO must be bracketed by wake/sleep, while force-wake paths are used when normal refcounting is unavailable. Reset behavior is chip-specific and includes documented host-hang risks around cold reset and CE state. Diagnostic CE accesses are synchronous polling loops with strict timeout and address-conversion assumptions. Interrupt handling must avoid races between INTx/MSI masking, CE summary checks, and NAPI completion. RX buffer lifetime is DMA-backed and split between normal CE RX, HTT buffer reuse, cleanup, and retry timer paths. Probe error unwinding has many stages, so ordering mistakes can leak IRQs, CE pipes, BAR mappings, timers, or core objects.

## Test/Build Signals

Build signals include successful module compilation for PCI and AHB, valid firmware declarations, and no unresolved HIF/CE/core symbols. Runtime signals include successful probe logs with selected IRQ/reset mode, stable chip-id validation, successful target initialized indication, firmware load and core registration, working HTT/HTC traffic under NAPI, no DMA mapping warnings, no lockdep complaints, clean suspend/resume, clean module remove, and useful coredumps when firmware crashes. Hardware regression tests should cover QCA988x, QCA6174/QCA9377 power-save devices, and QCA99x0-style address conversion/reset paths.
