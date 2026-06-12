# Research: sources/linux/drivers/net/wireless/ath/ath11k/pcic.c

## Purpose
This file implements PCI-common support shared by ath11k PCI-like transports. It selects MSI layouts by hardware revision, provides register read/write helpers with optional device wakeup, maps MSI users to vector/data ranges, configures CE and DP interrupts, runs CE tasklets and DP NAPI polling, and maps WMI services to Copy Engine pipes.

## Important APIs/Data Structures
Exported APIs include `ath11k_pcic_init_msi_config`, `ath11k_pcic_read32`, `ath11k_pcic_write32`, `ath11k_pcic_read`, `ath11k_pcic_get_msi_address`, `ath11k_pcic_get_user_msi_assignment`, `ath11k_pcic_get_ce_msi_idx`, `ath11k_pcic_config_irq`, `ath11k_pcic_free_irq`, `ath11k_pcic_ext_irq_enable`, `ath11k_pcic_ext_irq_disable`, `ath11k_pcic_ce_irqs_enable`, `ath11k_pcic_ce_irq_disable_sync`, `ath11k_pcic_start`, `ath11k_pcic_stop`, `ath11k_pcic_map_service_to_pipe`, and wake-IRQ exception helpers.

Static data includes `irq_name[]` and `ath11k_msi_config[]`, which define MHI/CE/WAKE/DP vector allocation for supported hardware revisions.

## Control Flow
MSI initialization scans `ath11k_msi_config[]` for `ab->hw_rev` and stores the selected config. Register access checks whether the device has completed init and whether the offset is outside the always-accessible BAR region; if so, it calls bus wake/release callbacks around direct or windowed access.

IRQ configuration first maps the `CE` MSI user and requests one IRQ per interrupt-enabled CE pipe, setting up a tasklet per pipe. It then maps the `DP` MSI user, allocates dummy netdevs for NAPI, assigns group IRQs based on ring masks, requests IRQs, and disables them until start. CE IRQ handlers disable the IRQ and schedule the tasklet; DP IRQ handlers disable group IRQs and schedule NAPI, which services SRNGs and reenables IRQs when budget permits.

## Dependencies
The file depends on ath11k core hardware parameters, CE helpers, DP SRNG servicing, Linux IRQ APIs, tasklets, NAPI/dummy netdev allocation, racy device wake/release callbacks supplied through `struct ath11k_pci_ops`, and MSI address/data stored in `ab->pci.msi`.

## Integration Points
`pci.c` calls this file during probe, HIF start/stop, IRQ enable/disable, and service-to-pipe mapping. `mhi.c` uses `ath11k_pcic_get_user_msi_assignment` for MHI vectors. CE and datapath code are serviced through the interrupt handlers installed here.

## Risks
Single-vector MSI mode intentionally skips per-CE/per-group enable/disable, so shared IRQ behavior must remain correct. Error handling in DP IRQ setup must free netdev/NAPI resources consistently; partial IRQ request failures are sensitive. Register reads continue after wakeup failure for crash-debug usefulness, so callers must treat data as possibly invalid when warnings occur. Service-to-pipe mapping returns `-ENOENT` if either direction is missing and uses `WARN_ON` for unexpected map shapes.

## Test/Build Signals
Build requires CE, DP, PCI-common, and NAPI support. Runtime validation includes MSI assignment for each supported hardware revision, CE interrupt handling and tasklet servicing, DP NAPI polling under traffic, IRQ enable/disable during start/stop and suspend, shared one-vector MSI operation, register reads after device init, and correct service-to-pipe mappings for WMI/HTC services.
