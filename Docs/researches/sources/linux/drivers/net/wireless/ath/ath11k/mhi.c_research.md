# Research: sources/linux/drivers/net/wireless/ath/ath11k/mhi.c

## Purpose
This file adapts ath11k PCI devices to the Linux MHI bus. It defines per-chip MHI channel/event/controller configurations, registers and unregisters an `mhi_controller`, handles MHI power-up and power-down, bridges MHI register access to ath11k PCI common register helpers, and reacts to MHI crash callbacks.

## Important APIs/Data Structures
The exported functions are `ath11k_mhi_register`, `ath11k_mhi_unregister`, `ath11k_mhi_start`, `ath11k_mhi_stop`, `ath11k_mhi_suspend`, `ath11k_mhi_resume`, `ath11k_mhi_coredump`, `ath11k_mhi_set_mhictrl_reset`, and `ath11k_mhi_clear_vector`.

Static controller data includes `ath11k_mhi_channels_qca6390`, `ath11k_mhi_events_qca6390`, `ath11k_mhi_config_qca6390`, and QCN9074 equivalents. Runtime state is stored in `struct ath11k_pci`, especially `mhi_ctrl`, `mhi_pre_cb`, `amss_path`, and the MSI-derived IRQ array attached to `mhi_ctrl->irq`.

## Control Flow
Registration allocates an MHI controller, points it at the PCI BAR, selects firmware data from bundled AMSS data or a legacy `mhi.bin` path, derives MHI MSI vectors from the ath11k MSI assignment table, configures the IOVA range, installs MHI callbacks, selects the controller config by hardware revision, and calls `mhi_register_controller`.

Power-up sets a longer boot timeout, calls `mhi_prepare_for_power_up`, then `mhi_sync_power_up`. Power-down chooses `mhi_power_down_keep_dev` for suspend or `mhi_power_down` for normal shutdown, then unprepares the controller. Suspend/resume directly call MHI PM helpers, with resume forced for devices that are functional outside the expected MHI M3 state. Status callbacks warn on system error/RDDM and queue reset work for non-unregistering devices, suppressing duplicate consecutive RDDM reset queues.

## Dependencies
The implementation depends on Linux MHI APIs, PCI/MSI APIs, firmware loading paths from ath11k core, device-tree memory discovery for fixed memory regions, and ath11k PCI common register access (`ath11k_pcic_read32`, `ath11k_pcic_write32`, `ath11k_pcic_get_user_msi_assignment`). It also uses `ath11k_pci_get_msi_irq` and ath11k device flags such as `ATH11K_FLAG_MULTI_MSI_VECTORS`, `ATH11K_FLAG_FIXED_MEM_RGN`, and `ATH11K_FLAG_UNREGISTERING`.

## Integration Points
`pci.c` calls this file during probe, HIF power-up/down, suspend/resume, and coredump collection. MHI firmware loading is coupled to ath11k firmware selection in core. MHI status callbacks integrate with ath11k recovery by queuing `reset_work`. The coredump path delegates RDDM download to `mhi_download_rddm_image`.

## Risks
IRQ assignment depends on the MSI user table having a valid `MHI` entry and on single-vector fallback handling `IRQF_SHARED | IRQF_NOBALANCING`. Fixed-memory IOVA derivation from the first device-tree memory node is platform-sensitive. MHI crash callbacks run asynchronously and must avoid reset work while unregistering. Error paths before `mhi_register_controller` must free the controller and leave `ab_pci->mhi_ctrl` clear; unregister assumes a fully registered controller and frees the IRQ array.

## Test/Build Signals
Build requires MHI, PCI, device tree, and ath11k PCI support. Runtime validation includes successful MHI registration for QCA6390/WCN6855/QCN9074 hardware revisions, boot through `mhi_sync_power_up`, suspend/resume cycles, single-vector and multi-vector MSI operation, firmware crash/RDDM reset work scheduling, and devcoredump paths that can download RDDM data.
