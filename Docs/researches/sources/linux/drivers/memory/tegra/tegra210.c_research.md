# Research: sources/linux/drivers/memory/tegra/tegra210.c

## Purpose
This file describes the Tegra210 memory-controller SoC data used by the common Tegra MC driver. It enumerates memory clients, SMMU software groups, reset lines, interrupt masks, and the exported `tegra210_mc_soc` descriptor.

## Important APIs and Data Structures
- `tegra210_mc_clients[]` maps device-tree memory client IDs to names, SMMU software groups, SMMU enable bits, latency allowance registers, default latency values, and some read-only SMMU cases.
- `tegra210_swgroups[]` maps Tegra SMMU software groups to MC register offsets.
- `tegra210_groups[]` creates a display SMMU group that combines DC and DCB software groups.
- `tegra210_smmu_soc` declares SMMU capabilities: client list, software groups, round-robin arbitration, request-limit support, TLB line count, and ASID count.
- `tegra210_mc_resets[]` maps MC reset IDs to control/status register offsets and bits using `TEGRA210_MC_RESET`.
- `tegra210_mc_intmasks[]` selects MC interrupt causes to enable.
- `tegra210_mc_soc` is the exported SoC descriptor consumed by the common Tegra MC platform driver.

## Control Flow
The file is table-driven. At probe time, common MC code consumes `tegra210_mc_soc`, registers clients and SMMU groups, enables interrupt masks, and exposes reset controls. Interrupt handling is delegated to shared Tegra30 handlers. Reset operations are delegated to `tegra_mc_reset_ops_common`.

## Dependencies
- Includes Tegra210 memory client binding IDs from `dt-bindings/memory/tegra210-mc.h`.
- Uses local `mc.h` for `struct tegra_mc_soc`, client descriptors, reset descriptors, common register descriptors, and shared operation tables.
- Depends on shared symbols such as `tegra30_mc_ops`, `tegra20_mc_regs`, and `tegra30_mc_irq_handlers`.

## Integration Points
- Device-tree nodes reference the client IDs defined by the binding header; those IDs must match `tegra210_mc_clients[]`.
- SMMU and IOMMU integration uses the swgroup and client data from this file.
- MC reset consumers use reset IDs backed by `tegra210_mc_resets[]`.
- EMC and interconnect behavior depends on the client latency allowance defaults and MC address/error masks.

## Risks
- Client-table ordering and IDs must remain consistent with common code expectations and binding values.
- Incorrect latency allowance defaults can cause underruns or excessive latency for isochronous clients.
- Read-only SMMU fields are annotated only in data; callers must respect shared MC helper behavior.
- Interrupt masks determine which errors are surfaced; missing bits can hide hardware faults.

## Test and Build Signals
- Build signal is successful Tegra MC compilation with Tegra210 bindings available.
- Runtime signals include probe success, registered reset controls, SMMU group creation, and useful MC error logs when enabled interrupts fire.
- Device-tree validation should exercise representative clients, SMMU mappings, and reset consumers.
