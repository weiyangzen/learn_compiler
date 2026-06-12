# Research: sources/linux/drivers/memory/tegra/tegra124.c

## Purpose

This file describes the Tegra124 and Tegra132 memory-controller instances for the shared Tegra MC driver. It is primarily a static SoC description: memory clients, SMMU software groups, reset lines, EMEM arbitration registers, interrupt masks, and interconnect aggregation behavior. The exported `tegra124_mc_soc` and `tegra132_mc_soc` descriptors let the common MC platform code bind board-specific device-tree nodes to the correct register layout and client metadata.

## Important APIs/data structures

- `tegra124_mc_clients` is the main client table. Each entry maps a client ID and name to optional SMMU enable-bit registers and latency-allowance (`la`) register fields.
- `tegra124_swgroups` maps SMMU software group IDs to group names and MC register offsets.
- `tegra124_groups` defines a DRM SMMU group containing display and VIC software groups.
- `tegra124_mc_resets` lists hot-reset controls for engines such as AFI, display, host controller, HDA, ISP2, VDE, VI, VIC, XUSB, SDMMC, and GPU.
- `tegra124_mc_icc_ops` supplies Tegra124-specific interconnect callbacks: `xlate_extended`, `aggregate`, and `set`.
- `tegra124_smmu_soc` and `tegra132_smmu_soc` describe the SMMU capabilities: clients, software groups, group mappings, round-robin arbitration, request limits, TLB lines, and ASIDs.
- `tegra124_mc_soc` and `tegra132_mc_soc` are the exported SoC descriptors consumed by the shared MC driver.

## Control flow

There is no platform-driver probe in this file. The common Tegra MC driver selects the exported SoC descriptor elsewhere and uses the tables to initialize the memory controller. Interconnect client translation goes through `tegra124_mc_of_icc_xlate_extended()`, which looks up the requested client node by ID, allocates an `icc_node_data`, and tags display, PTC, and VI clients as isochronous. Bandwidth aggregation then reaches `tegra124_mc_icc_aggreate()`, which scales ISO peak bandwidth by 400 percent before adding it to the aggregate request. The `set` hook is currently a no-op placeholder for PTSA programming.

## Dependencies

The file depends on `dt-bindings/memory/tegra124-mc.h` for reset and memory-client IDs and on `mc.h` for Tegra MC, SMMU, reset, interrupt, and interconnect structure definitions. It references shared symbols such as `tegra_mc_reset_ops_common`, `tegra30_mc_ops`, `tegra20_mc_regs`, and `tegra30_mc_irq_handlers`; those are integration points with the common Tegra MC implementation and older-generation register definitions, not local implementations.

## Integration points

The exported SoC descriptors provide client tables to the MC core, SMMU client metadata to the Tegra SMMU path, reset metadata to common reset operations, interrupt mask data to MC error handling, and ICC callbacks to the Linux interconnect framework. `tegra124_mc_emem_regs` identifies EMEM arbitration registers that the wider MC code can save, restore, or expose. Device-tree interconnect phandles are expected to use client IDs matching `tegra124_mc_clients`.

## Risks

Client IDs are used both as protocol IDs and as indexes into `mc->soc->clients` in the ICC translation path, so table ordering must stay consistent with the numeric IDs. ISO tagging is hard-coded by software group; adding new display-like clients without updating this function can under-reserve bandwidth. The `set` callback does not program PTSA despite the TODO, so interconnect requests affect aggregation semantics but not local arbitration knobs in this file. Conditional compilation splits Tegra124 and Tegra132 descriptors, so build coverage needs both relevant architecture options.

## Test/build signals

Build coverage should include `CONFIG_ARCH_TEGRA_124_SOC` and `CONFIG_ARCH_TEGRA_132_SOC` to compile both exported descriptors. Runtime signals include successful MC probe with SMMU enabled, device-tree ICC phandle resolution for known clients, reset-controller consumers resolving Tegra124 reset IDs, and MC interrupt handling using the declared masks. There are no self-tests in this file; failures are most likely to show as probe deferral, invalid ICC client IDs, SMMU attachment faults, or missing reset lines.
