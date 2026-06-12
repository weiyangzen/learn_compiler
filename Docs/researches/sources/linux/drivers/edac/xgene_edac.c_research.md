# Research: sources/linux/drivers/edac/xgene_edac.c

## Purpose
This driver registers EDAC coverage for AppliedMicro/APM X-Gene SoCs. It covers several hardware error domains from one platform driver: memory controllers, PMD CPU L1/L2 cache blocks, L3 cache controllers, and SoC/IOB fabric errors. It supports both polling and interrupt EDAC operation and exposes debugfs error injection hooks when `CONFIG_EDAC_DEBUG` is enabled.

## Important APIs and Data Structures
The top-level `struct xgene_edac` owns syscon regmaps, PCP CSR MMIO, child lists, locks, and memory-controller registration masks. `struct xgene_edac_mc_ctx` backs `mem_ctl_info` memory-controller instances. `struct xgene_edac_pmd_ctx` and `struct xgene_edac_dev_ctx` back EDAC device instances for PMD, L3, and SoC reporting.

Important APIs include `edac_mc_alloc()`, `edac_mc_add_mc()`, `edac_mc_handle_error()`, `edac_device_alloc_ctl_info()`, `edac_device_add_device()`, `edac_device_handle_ce()`, and `edac_device_handle_ue()`. Hardware access is through `readl()`/`writel()` and `regmap_read()`/`regmap_write()`. DT integration uses child compatible strings such as `apm,xgene-edac-mc`, `apm,xgene-edac-pmd`, `apm,xgene-edac-l3`, and `apm,xgene-edac-soc`.

## Control Flow
`xgene_edac_init()` refuses to load if GHES owns EDAC devices, normalizes `edac_op_state`, and registers the platform driver. `xgene_edac_probe()` allocates the top-level context, resolves required syscon regmaps, maps PCP CSR space, requests up to three shared IRQs in interrupt mode, creates a debugfs directory, then walks available OF children and calls the matching add helper.

Memory-controller checks read top-level PCP status, scan rank error registers, report corrected and uncorrected memory events, clear per-rank status, and report controller address-match errors. PMD checks handle per-CPU L1 ICF/LSU/MMU status and shared L2/L2 timeout registers. L3 checks report syndrome, way, agent, address, and bank, with v1-specific promotion of some correctable-looking syndromes to uncorrectable. SoC checks dispatch to IOB/XGIC/RB/PA reporters and memory parity naming tables. In interrupt mode `xgene_edac_isr()` dispatches the same check routines based on PCP status bits.

## Dependencies
The file depends on EDAC core, platform devices, Open Firmware, syscon/regmap, MMIO helpers, interrupt handling, debugfs via EDAC helpers, and `edac_module.h`. The hardware description must provide PCP MMIO and phandles named `regmap-csw`, `regmap-mcba`, `regmap-mcbb`, `regmap-efuse`, and optionally `regmap-rb`.

## Integration Points
The driver integrates with the kernel EDAC memory-controller and EDAC device subsystems, OF platform matching for `apm,xgene-edac`, syscon providers for shared registers, and debugfs error injection nodes. It also interacts with GHES by refusing to register when firmware-first GHES devices are present.

## Risks
Interrupt enablement for MCUs is sensitive: top-level MCU interrupts are enabled only after all active MCUs are registered to avoid uncleared interrupts. Several remove paths pass copied device objects or parent devices into EDAC deletion APIs, so lifecycle assumptions should be checked during changes. The driver silently ignores failed child registration calls in probe, which can leave partial EDAC coverage. Hardware status clearing relies on write-one/write-value semantics that must match the SoC revision.

## Test and Build Signals
Build coverage comes from the EDAC X-Gene Kconfig selection and requires OF, regmap, and EDAC core symbols. Runtime signals include platform probe logs for each registered MC/PMD/L3/SoC block, EDAC sysfs entries, debugfs injection files under EDAC debug builds, and corrected/uncorrected event counters changing after injected or real hardware errors.
