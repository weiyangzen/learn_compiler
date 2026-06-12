# Research: sources/linux/drivers/net/wireless/ath/ath12k/ahb.c

## Purpose
`ahb.c` implements ath12k AHB platform-bus support. It registers family-specific AHB platform drivers, maps device resources, controls clocks and remote processors, configures copy-engine and external interrupts, provides HIF operations, coordinates user protection-domain signaling, powers firmware up/down, and tears resources down during remove or recovery.

## Important APIs/Data Structures
- `ath12k_ahb_family_drivers[]` stores one registered AHB family driver per `enum ath12k_device_family`.
- `irq_name[]` and `enum ext_irq_num` map platform IRQ names to ath12k copy-engine and data-path ring interrupt indices.
- `ath12k_ahb_hif_ops` provides the HIF backend: start/stop, MMIO read/write, IRQ enable/disable, service-to-pipe mapping, and power up/down.
- Public exported APIs are `ath12k_ahb_register_driver()` and `ath12k_ahb_unregister_driver()`.
- Resource and lifecycle helpers include `ath12k_ahb_resource_init/deinit`, `ath12k_ahb_configure_rproc/deconfigure_rproc`, `ath12k_ahb_config_irq`, `ath12k_ahb_probe`, `ath12k_ahb_remove`, and power helpers.

## Control Flow
Probe sets a 32-bit DMA mask, allocates `ath12k_base` with `struct ath12k_ahb` private storage, attaches AHB HIF ops, identifies the registered device family by OF match table, calls the family probe hook, marks fixed memory if DT has `memory-region`, runs core pre-init, maps MMIO/CE resources and enables the XO clock, initializes HAL SRNGs and CE pipes, initializes QMI CE config, configures remoteproc/user-PD signaling, requests IRQs, runs family arch init, and finally starts ath12k core init.

IRQ setup requests CE IRQs with workqueue handlers and external ring IRQs with NAPI groups derived from hardware ring masks. Power-up and power-down coordinate SCM-authenticated firmware loading, remoteproc state, SMP2P/user-PD messages, QMI firmware indication, and family-specific AHB operations. Remove waits for recovery when needed, marks unregistering, cancels restart/QMI work, cleans hardware groups/core, and frees resources.

## Dependencies
The file includes Linux DMA, Qualcomm SCM, OF/platform, remoteproc, MDT loader, SMEM state, and ath12k `ahb.h`, `debug.h`, and `hif.h`. It depends on core ath12k allocation/init/deinit, HAL SRNG, CE pipe management, QMI firmware indication, remoteproc SSR notifier APIs, platform IRQ names, device-tree properties, clocks, and hardware parameter tables.

## Integration Points
- Family-specific AHB drivers register through `ath12k_ahb_register_driver()` with OF match tables and `probe`, `arch_init`, and `arch_deinit` hooks.
- Core ath12k uses `ath12k_ahb_hif_ops` for MMIO access, IRQ control, CE service mapping, and power sequencing.
- Remoteproc and SMEM state provide root/user protection-domain readiness and stop/spawn handshakes.
- CE, DP, HAL, and NAPI integration happens through IRQ handlers and ring-mask grouping.
- Kbuild includes this file only when `CONFIG_ATH12K_AHB` is enabled.

## Risks
- Probe has many staged resources; error unwinding must remain in exact reverse order to avoid leaked clocks, ioremaps, remoteproc refs, IRQ/NAPI state, or CE/HAL resources.
- IRQ names and enum indices must match device-tree interrupt names and hardware ring masks.
- Remoteproc/user-PD completion timeouts can leave firmware partially booted or stopped.
- CE remap logic splits MMIO accesses based on `cmem_offset`; incorrect hardware parameters can read/write the wrong address space.
- Family driver registration is global and rejects duplicate IDs; ordering matters when multiple family modules exist.

## Test/Build Signals
- Build requires `CONFIG_ATH12K_AHB=y` with remoteproc, SCM, and MDT loader dependencies.
- Probe success signals include DMA mask setup, OF family match, MMIO mapping, XO clock enable, HAL/CE init, remoteproc notifier registration, IRQ request success, family arch init, and core init.
- Runtime signals include CE and external IRQ handling, NAPI polling, service-to-pipe mapping success, QMI firmware indication completion, clean remove, and recovery completion before unregister.
