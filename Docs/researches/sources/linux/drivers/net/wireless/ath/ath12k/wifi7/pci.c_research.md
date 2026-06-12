# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/pci.c

## Purpose
This file registers the Wi-Fi 7 ath12k PCI frontend, maps Qualcomm PCI device IDs to ath12k hardware revisions and PCI behavior, configures MSI user/vector layout, handles WCN7850-class bus wake/release via MHI, reads SoC hardware version registers, and calls Wi-Fi 7 hardware initialization.

## Important APIs/data structures
`ath12k_wifi7_pci_id_table` matches QCN9274, WCN7850, and QCC2072 device IDs. `ath12k_wifi7_msi_config` assigns 16 total MSI vectors across MHI, CE, and DP users. `ath12k_wifi7_pci_ops_qcn9274` has no wake/release callbacks, while `ath12k_wifi7_pci_ops_wcn7850` wraps `mhi_device_get_sync()` and `mhi_device_put()`.

`ath12k_wifi7_pci_probe()` is the key probe hook. It sets MSI config, static window mapping, BDF search mode, PCI ops, window register address, target memory mode, and `ab->hw_rev` based on device ID and hardware major version. `ath12k_wifi7_pci_init()` and `ath12k_wifi7_pci_exit()` register/unregister the Wi-Fi 7 PCI driver.

## Control flow
Registration passes `ath12k_wifi7_pci_driver` to the common ath12k PCI layer. Probe retrieves the existing `ath12k_base` from PCI drvdata, validates PCI private state, switches on the PCI device ID, optionally reads `TCSR_SOC_HW_VERSION`, maps supported major versions to hardware revisions, rejects unknown versions with `-EOPNOTSUPP`, then calls `ath12k_wifi7_hw_init()`.

## Dependencies
The file depends on Linux PCI APIs, common ath12k PCI/core/HIF/MHI/HAL/DP headers, wifi7 `hw.h`, and register macros. Hardware version reads use `ath12k_pci_read32()` after setting `ab_pci->window_reg_addr`.

## Integration points
This is the bus entry point into `hw.c`. It chooses QCN9274, WCN7850, or QCC2072 hardware revisions that select MHI configs from `mhi.c`, WMI init functions from `wmi.c`, and HAL/hardware params from `hw.c`. The registered `reg_base` supplies UMAC and CE base offsets for common PCI register access.

## Risks
Probe assumes `pci_get_drvdata(pdev)` has already been populated by common PCI setup. Hardware version must be read only after `window_reg_addr` is set. Unsupported SoC major versions are hard failures. QCC2072 bypasses version register matching and assumes a single version, which may need revisiting if new revisions appear.

## Test/build signals
Build validates PCI IDs, driver struct fields, and shared ath12k API references. Runtime signals include module/driver registration, successful probe for each device ID, correct hw_rev selection, firmware boot after `ath12k_wifi7_hw_init()`, MSI allocation across MHI/CE/DP, and bus wake/release on WCN7850-class suspend/resume paths.
