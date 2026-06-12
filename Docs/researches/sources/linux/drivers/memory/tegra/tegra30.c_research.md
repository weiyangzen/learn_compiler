# Research: sources/linux/drivers/memory/tegra/tegra30.c

## Purpose
This file describes Tegra30 memory-controller SoC data and implements Tegra30-specific interconnect latency tuning. It exports `tegra30_mc_soc` for the common Tegra MC driver.

## Important APIs and Data Structures
- `tegra30_mc_emem_regs[]` lists MC EMEM arbitration registers that are saved/programmed with timing data.
- `tegra30_mc_clients[]` maps MC client IDs to names, software groups, SMMU bits, latency allowance registers/defaults, and FIFO sizes.
- `tegra30_swgroups[]`, `tegra30_group_drm[]`, and `tegra30_smmu_soc` define SMMU grouping and capabilities.
- `tegra30_mc_resets[]` maps reset IDs to MC control/status bits.
- `tegra30_mc_tune_client_latency()` computes latency allowance ticks from client FIFO size, requested bandwidth, and group-specific compensation.
- `tegra30_mc_icc_set()` converts ICC peak bandwidth to MB/s and programs latency allowance.
- `tegra30_mc_of_icc_xlate_extended()` maps DT ICC args to nodes and tags isochronous clients.
- `tegra30_mc_soc` ties together clients, SMMU, EMEM timing registers, reset ops, ICC ops, IRQ handling, and address/error masks.

## Control Flow
The common MC driver consumes `tegra30_mc_soc` during probe. ICC path translation marks display, PTC, and VI-style clients as ISO. Aggregation boosts ISO peak bandwidth to reserve margin. Set callbacks skip ICC pre-initialization, convert peak bandwidth to MB/s, and call the latency-tuning function, which computes an arbitration wait budget and writes the client's latency allowance field.

## Dependencies
- Includes Linux device/OF/slab headers, Tegra30 memory binding IDs, and local `mc.h`.
- Uses common Tegra MC read/write helpers, ICC helper macros, and shared reset/IRQ/ops structures.
- Depends on client FIFO sizes being present in the client table for latency calculations.

## Integration Points
- Device-tree memory client IDs and ICC paths map into `tegra30_mc_clients[]`.
- Tegra30 EMC timing code expects matching MC timing rates and uses the EMEM register list.
- SMMU and DRM clients are grouped for shared IOMMU handling.
- Reset consumers use the reset descriptors exposed through common MC reset ops.

## Risks
- The ICC aggregate function name contains a typo (`aggreate`) but is consistently referenced locally; renaming would need care.
- Latency tuning is sensitive to FIFO sizes, bandwidth units, and `mc->tick`.
- Some clients are intentionally skipped from latency tuning; changing group behavior can alter CPU/PTC latency.
- Incorrect ISO tagging can under-reserve or over-reserve memory bandwidth.

## Test and Build Signals
- Build signal is successful Tegra30 MC compilation with interconnect support.
- Runtime signals include registered ICC nodes, valid SMMU groups, functioning reset controls, and latency allowance writes during bandwidth votes.
- EMC integration should verify MC and EMC timing tables have equal counts and rates.
