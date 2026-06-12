# Research: sources/linux/drivers/net/wireless/ath/ath11k/ahb.c

## Purpose
`ahb.c` is the platform/AHB bus glue for ath11k SoCs. It binds OF-compatible devices such as IPQ8074, IPQ6018, WCN6750, and IPQ5018, wires the selected hardware revision to core ath11k initialization, owns AHB register access, configures Copy Engine and datapath interrupts, manages remoteproc power, and sets up fixed firmware/MSA resources where required.

## Important APIs and data structures
- `ath11k_ahb_of_match` maps device-tree compatible strings to `enum ath11k_hw_rev` values consumed by `ath11k_core_pre_init()`.
- `irq_name[]` and `enum ext_irq_num` define the named platform IRQ contract for CE and datapath rings.
- `ath11k_ahb_hif_ops_ipq8074` implements direct AHB `struct ath11k_hif_ops`; `ath11k_ahb_hif_ops_wcn6750` delegates much of the path to PCIC helpers while retaining AHB power/suspend hooks.
- `ath11k_ahb_pci_ops_wcn6750` supplies MSI IRQ and static-window register access for WCN6750 hybrid bus handling.
- Probe/remove entry points are `ath11k_ahb_probe()`, `ath11k_ahb_remove()`, and `ath11k_ahb_shutdown()`.
- Resource helpers include `ath11k_ahb_setup_resources()`, `ath11k_ahb_ce_remap()`, `ath11k_ahb_fw_resources_init()`, `ath11k_core_get_rproc()`, and `ath11k_ahb_setup_smp2p_handle()`.

## Control flow
Probe chooses HIF and PCI-style ops based on `hw_rev`, sets 32-bit DMA, allocates `ath11k_base`, registers PCI ops if needed, initializes hardware params, maps MMIO/MSI resources, remaps CE registers, initializes fixed firmware memory/IOMMU resources, initializes HAL SRNGs, allocates CE pipes, populates QMI CE config, acquires the remoteproc, creates the core, configures IRQs, and triggers QMI cold-boot firmware reset. Startup through HIF enables CE interrupts and posts CE RX buffers. CE IRQ handlers disable the CE interrupt, schedule a tasklet, service the CE pipe via `ath11k_ce_per_engine_service()`, then re-enable it. External datapath IRQs disable their group and schedule NAPI; poll calls `ath11k_dp_service_srng()` and re-enables IRQs when the budget is not exhausted.

## Dependencies
This file depends directly on Linux platform device, OF, DMA/IOMMU, remoteproc, SMEM/SMP2P, and NAPI/IRQ infrastructure. Within ath11k it calls into core, CE, HAL, HIF, QMI, PCIC/PCI, datapath, firmware, and debug helpers. The CE IRQ programming uses `ce_ie_addr` from `ab->hw_params`, while external IRQ grouping is derived from `ab->hw_params.ring_mask`.

## Integration points
`ahb.c` is the bus driver that hands an initialized `ath11k_base` to `core.c`. It feeds QMI with target CE maps from `core.c`/`ce.h`, routes HIF operations used by core suspend/resume/start/stop, binds CE interrupts to `ce.c`, and maps datapath ring IRQs to NAPI service. WCN6750 integrates with PCIC MSI and register window helpers even though the platform device is still matched through AHB.

## Risks
The IRQ name table must match device-tree interrupt names and ring-mask assumptions; mismatches cause missing datapath or CE interrupts. Error unwinding is long and order-sensitive because HAL SRNGs, CE rings, IOMMU mappings, SMP2P handles, and remoteproc state have separate lifetimes. WCN6750 static-window register selection depends on offset ranges and can misroute register access if hardware offsets change. Suspend/resume relies on wake IRQ indexing and SMP2P completion timing, so device-tree or firmware disagreement can lead to timeouts.

## Test/build signals
Build coverage should include `CONFIG_ATH11K_AHB` platforms and the WCN6750 hybrid path. Runtime signals include successful platform probe, QMI firmware boot, CE interrupt delivery, NAPI datapath traffic, clean remove/shutdown, and suspend/resume logs. Useful failure signatures are `failed to configure irq`, `failed to setup msa resources`, `failed to get rproc`, and WoW/SMP2P timeout warnings.
