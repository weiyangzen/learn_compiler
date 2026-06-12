# Research: sources/linux/drivers/net/wireless/ath/ath11k/pci.c

## Purpose
This file is the ath11k PCI bus driver. It matches supported Qualcomm PCIe WLAN devices, claims BAR/DMA/MSI resources, selects hardware revisions, registers MHI, configures CE/DP IRQs, powers firmware up and down, implements HIF operations for the core driver, handles system PM, and packages firmware crash dumps when devcoredump is enabled.

## Important APIs/Data Structures
The central runtime object is `struct ath11k_pci` from `pci.h`, stored in `ath11k_base::drv_priv`. Static objects include the PCI ID table, per-chip `ath11k_pci_ops`, `msi_config_one_msi`, `ath11k_pci_hif_ops`, PM ops, and the `pci_driver`.

Important local flows are `ath11k_pci_probe`, `ath11k_pci_remove`, `ath11k_pci_power_up`, `ath11k_pci_power_down`, BAR claiming/freeing helpers, MSI allocation/configuration helpers, register-window read/write helpers, reset helpers, ASPM helpers, and optional coredump functions.

## Control Flow
Probe allocates `ath11k_base`, claims PCI resources, records PCI IDs, registers chip-specific PCI ops, reads hardware version registers, initializes MSI configuration, allocates MSI vectors with single-vector fallback, runs core pre-init, registers MHI, initializes HAL SRNGs, allocates CE pipes, prepares QMI CE config, requests IRQs through `pcic.c`, refreshes MSI data, and calls `ath11k_core_init`. On success it may perform a cold-boot firmware reset.

Power-up resets hardware, disables ASPM during firmware download, enables MSI, starts MHI, and selects static register windows when supported. Power-down restores ASPM, forces wake, disables MSI, stops MHI, clears init state, and performs a software reset. Remove handles QMI-failure and normal paths separately, cancels reset/dump work, deinitializes core/firmware/MHI/IRQs/MSI/BARs/HAL/CE, and frees the base object.

## Dependencies
The file depends on Linux PCI/MSI/PM/module APIs, MHI, device tree, DMA masks, vmalloc/devcoredump support, and ath11k subsystems: core, HIF, MHI, PCIC, QMI, HAL, CE, debug, firmware, and coredump helpers. Register access outside the first PCI window is delegated through `pcic.c` callbacks.

## Integration Points
The module registers `ath11k_pci_driver` and provides `ath11k_hif_ops` to ath11k core. MHI registration comes from `mhi.c`; IRQ setup and common PCI operations come from `pcic.c`; QMI CE setup uses hardware parameters and CE shadow configuration; firmware readiness proceeds through core/QMI callbacks. System suspend/resume flows call ath11k core PM entry points.

## Risks
Probe has many staged resources, so unwind order is critical. Single-MSI fallback changes interrupt flags and leaves ASPM disabled after start to avoid MHI M2 hangs. Register-window selection is protected by `window_lock`; direct access without the helper risks corrupt window state. Hardware version matching for WCN6855/QCA2066/QCA6698 depends on TCSR registers. Devcoredump copies from MHI and QMI memory regions and assumes segment sizes remain consistent while packaging the dump.

## Test/Build Signals
Build with PCI, MHI, ath11k, and optionally `CONFIG_DEV_COREDUMP` and `CONFIG_PM`. Runtime signals include successful probe for QCA6390, QCN9074, WCN6855, QCA2066, and QCA6698 IDs; MSI allocation in both full-vector and one-vector modes; firmware boot through MHI/QMI; suspend/resume and shutdown; hot/remove cleanup; crash dump collection; and stable register access across dynamic/static PCI windows.
