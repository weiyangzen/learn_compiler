# Research: sources/linux/include/soc/tegra/mc.h

## Purpose

This header defines the public and SoC-description interfaces for the Tegra memory controller, including memory clients, SMMU integration, hotreset controls, interrupt/error register layout, EMC timing programming, carveout queries, and interconnect-provider support.

## Important APIs/data structures

- `struct tegra_mc_timing`: EMC timing entry keyed by rate and containing register data.
- `struct tegra_mc_client`: memory-client descriptor with hardware ID, BPMP ID, interconnect client type, name, SWGROUP or SID, FIFO size, SMMU/latency-allowance/SID register fields.
- `struct tegra_smmu_swgroup`, `struct tegra_smmu_group_soc`, and `struct tegra_smmu_soc`: Tegra SMMU descriptor tables for clients, swgroups, groups, arbitration support, TLB lines, and ASID count.
- `struct tegra_mc_reset`, `struct tegra_mc_reset_ops`: hotreset metadata and operation callbacks for assert/deassert, DMA block/unblock, idling checks, and reset status.
- `struct tegra_mc_icc_ops`: interconnect callbacks for bandwidth set, aggregate, phandle translation, extended translation, and bandwidth reporting.
- `struct tegra_mc_ops`: SoC-specific probe/remove/resume/probe-device hooks.
- `struct tegra_mc_regs`, `struct tegra_mc_intmask`, and `struct tegra_mc_soc`: register layout, interrupt masks, and full SoC capability descriptor.
- `struct tegra_mc`: runtime memory-controller state including BPMP handle, MMIO regions, per-channel registers, clock, SMMU, timings, reset controller, ICC provider, lock, and debugfs root.
- Public APIs: `tegra_mc_write_emem_configuration()`, `tegra_mc_get_emem_device_count()`, `devm_tegra_memory_controller_get()`, `tegra_mc_probe_device()`, and `tegra_mc_get_carveout_info()`.

## Control flow

The memory-controller driver selects a `struct tegra_mc_soc` table, maps controller registers, initializes timings, optional SMMU, reset controller, interrupt handling, debugfs, and interconnect provider. Device drivers can obtain the controller with `devm_tegra_memory_controller_get()` and call `tegra_mc_probe_device()` for SoC-specific client setup. EMC timing changes use `tegra_mc_write_emem_configuration()` for a selected rate, and carveout users query protected memory regions through `tegra_mc_get_carveout_info()`.

## Dependencies

The header depends on debugfs, interconnect provider APIs, interrupts, reset controller, Tegra ICC types, generic Linux types, and optional BPMP/SMMU support through forward declarations. `CONFIG_TEGRA_IOMMU_SMMU` controls SMMU probe/remove availability, and `CONFIG_TEGRA_MC` controls public memory-controller acquisition/probe/carveout APIs.

## Integration points

It integrates with Tegra SMMU/IOMMU, BPMP bandwidth manager support, Linux interconnect consumers, reset-controller consumers, protected-memory carveout users, debugfs diagnostics, and platform device probing. Memory clients described here must match SoC-specific hardware tables and device-tree/interconnect IDs.

## Risks

The descriptor tables encode hardware IDs, register offsets, masks, stream IDs, interrupt masks, and address widths; incorrect values can break DMA isolation, latency allowance, reset behavior, or error reporting. The unioned `swgroup`/`sid` field changes meaning across generations. Optional stubs return success-like `NULL` for SMMU probe but `-ENODEV` for MC APIs, so callers must interpret each correctly. Interconnect aggregation affects memory bandwidth votes and can cause performance or display/audio underrun problems if wrong.

## Test/build signals

Build coverage includes `CONFIG_TEGRA_MC`, `CONFIG_TEGRA_IOMMU_SMMU`, interconnect, reset-controller, and debugfs combinations. Runtime signals include successful MC probe, valid interrupt/error logs on injected faults, populated ICC nodes, working memory bandwidth votes, successful device-specific MC setup, correct carveout base/size reporting, and stable DMA/IOMMU behavior for clients.
