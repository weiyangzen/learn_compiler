# Research: sources/linux/drivers/net/wireless/ath/ath12k/pci.c

## Purpose

This file is the ath12k PCI transport driver. It claims PCI devices, maps BAR registers, allocates MSI vectors, configures CE and DP interrupts, registers MHI, powers firmware up/down, exposes HIF operations to core code, handles suspend/resume/shutdown, and registers per-device-family PCI drivers.

## Important APIs/Data Structures

- `ath12k_pci_probe()` and `ath12k_pci_remove()` own PCI device attach/detach.
- `struct ath12k_hif_ops ath12k_pci_hif_ops` connects core code to PCI start/stop, MMIO read/write, power, IRQ, MSI, CE, service-pipe, suspend/resume, panic, and optional coredump operations.
- `ath12k_pci_read32()` and `ath12k_pci_write32()` implement BAR-windowed register access with wake/release hooks.
- `ath12k_pci_msi_alloc()`, `ath12k_pci_get_user_msi_assignment()`, and `ath12k_pci_config_irq()` manage MSI users for MHI, CE, WAKE, and DP.
- CE IRQs are serviced through per-pipe work items; DP/ext IRQs are grouped into NAPI pollers that call `ath12k_dp_service_srng()`.

## Control Flow

Probe allocates `ath12k_base`, claims and maps the PCI BAR, selects a registered device-family implementation, allocates MSI vectors, runs core pre-init, registers MHI, initializes HAL SRNGs, allocates CE pipes, initializes QMI CE configuration, requests CE/DP IRQs, refreshes MSI data after `request_irq()`, runs family `arch_init()`, and finally calls `ath12k_core_init()`.

Power-up resets target PCI/MHI state, disables ASPM during firmware download, enables MSI, optionally writes a multi-QRTR node ID, starts MHI, and selects static BAR windows when supported. Runtime start marks init done, restores ASPM only for multi-vector MSI, enables CE IRQs, and posts CE RX buffers. Stop disables/synchronizes CE IRQs and cleans CE pipes. Power-down restores ASPM, force-wakes the device, disables MSI, stops MHI, clears init state, and performs a software reset.

Interrupt flow separates CE and DP. CE handlers disable the pipe IRQ and queue bottom-half work to service the CE engine before re-enabling. DP/ext handlers disable group IRQs and schedule NAPI; NAPI services SRNG rings and re-enables IRQs when work is below budget.

## Dependencies

- Linux PCI/MSI/module/NAPI/vmalloc APIs.
- ath12k core, HIF, MHI, HAL, CE, DP, coredump, and debug facilities.
- Hardware parameters from `ab->hw_params`, including CE maps, ring masks, MHI config, register bases, firmware features, ASPM support, and max radio/device settings.
- Device-family drivers registered through `ath12k_pci_register_driver()`.

## Integration Points

- Core code talks to PCI only through `ath12k_hif_ops`.
- MHI integration provides firmware boot transport and RDDM coredump data.
- QMI integration receives CE and service-to-pipe configuration, service instance IDs, and optional multi-QRTR instance programming.
- HAL/DP integration depends on MSI values, SRNG initialization, ring masks, and NAPI groups.
- Device-family modules plug in via `ath12k_pci_register_driver()` with probe, arch init/deinit, ID table, and register-base data.

## Risks

- Probe error unwinding is long and order-sensitive. Any new allocation must be paired with cleanup at the correct label.
- BAR window selection is protected by `window_lock`; incorrect offset classification or stale window state can read/write the wrong target register.
- Single-vector MSI mode intentionally keeps ASPM disabled after start to avoid MHI M2 issues, so power-management changes must preserve that behavior.
- IRQ enable/disable paths use both flags and synchronization. Missing `synchronize_irq()`, `napi_disable()`, or work cancellation can race removal or reset.
- Some coredump code is conditional and copies from MHI/target memory; segment sizing and availability must be exact to avoid corrupt dumps.

## Test/Build Signals

- Build signal: PCI family drivers can register and all HIF ops resolve.
- Probe signal: kernel logs show BAR mapping, MSI vector allocation, MHI registration, CE/DP IRQ request, arch init, and core init success.
- Runtime signal: CE interrupts, DP NAPI polling, firmware boot, QMI exchange, and data rings operate without IRQ storms or stalled rings.
- PM signal: suspend/resume and shutdown call the core/HIF paths without MHI timeouts.
- Crash signal: panic/reset and optional devcoredump paths produce usable reset/coredump behavior.
