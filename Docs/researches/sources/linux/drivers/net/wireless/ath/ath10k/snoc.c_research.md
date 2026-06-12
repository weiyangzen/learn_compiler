# Research: sources/linux/drivers/net/wireless/ath/ath10k/snoc.c

## Purpose
Implements the Qualcomm SNOC/platform bus backend for WCN3990 ath10k devices. It manages memory-mapped CE pipes, platform resources, regulators/clocks/power sequencing, QMI WLAN enablement, MSA firmware memory, modem subsystem notifications, interrupts, NAPI, and firmware crash dumps.

## Important APIs/Data Structures
Exports `ath10k_snoc_fw_indication()` and `ath10k_snoc_fw_crashed_dump()` and registers `ath10k_snoc_driver`. Key static tables are `host_ce_config_wlan`, `target_ce_config_wlan`, `target_service_to_ce_map_wlan`, `target_shadow_reg_cfg_map`, regulator names, clock names, and device-tree match data. The HIF and bus vtables are `ath10k_snoc_hif_ops` and `ath10k_snoc_bus_ops`.

## Control Flow
Probe creates ath10k core/private state, maps `membase`, reads IRQs/properties, allocates CE pipes, requests IRQs, gets power resources, sets up MSA and firmware/IOMMU resources, initializes QMI, and registers modem notifications. QMI ready indications register the ath10k core. Power-up enables regulators/clocks/pwrseq, sends QMI WLAN enable with CE configuration, allocates RRI, initializes CE pipes, and enables interrupts. IRQs disable their CE, mark a pending bit, and schedule NAPI, which services CEs and HTT completions.

## Dependencies
Depends on platform/OF, DMA/IOMMU, regulators, clocks, pwrseq, Qualcomm remoteproc SSR notifiers, QMI WLFW, ath10k CE/HTC/HTT/HIF/core/coredump, NAPI, timers, and memory-mapped IO helpers.

## Integration Points
SNOC integrates ath10k with WCN3990 firmware through QMI-provided target CE/service maps and MSA memory. It maps HTC/WMI/HTT/pktlog services to CE pipes and exposes firmware-ready/down events to ath10k core registration and recovery.

## Risks
High-risk areas include CE table consistency, IRQ-to-CE mapping, DMA mapping/unmapping, rx buffer replenishment retries, recovery flags during modem shutdown/crash, reserved-memory versus coherent MSA allocation, and IOMMU firmware mapping. A mismatch between DT resources and static WCN3990 assumptions prevents probe or causes data path failures.

## Test/Build Signals
Build needs platform, OF, QMI, CE, and WCN3990 ath10k support. Runtime signals include successful DT match, QMI ready indication, `ath10k_core_register`, CE IRQ service, HTT RX/TX traffic, suspend wake IRQ behavior, and crash dumps containing MSA data during firmware failure.
