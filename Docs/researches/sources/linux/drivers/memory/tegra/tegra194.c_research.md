# Research: sources/linux/drivers/memory/tegra/tegra194.c

## Purpose

This file is the Tegra194 memory-controller SoC description. It does not implement new probe logic; instead it provides a Tegra194-specific memory-client table, interrupt mask, and exported `tegra194_mc_soc` descriptor that reuses Tegra186 MC operations for register mapping, child population, SID override, and resume behavior.

## Important APIs/data structures

- `tegra194_mc_clients` maps Tegra194 memory-client IDs to names, default SIDs, and SID override/security register offsets.
- `tegra194_mc_intmasks` enables decode, security, VPR, MTS, route sanity, generalized carveout, and EMEM error reporting.
- `tegra194_mc_soc` exports the descriptor consumed by the shared Tegra MC driver.
- The descriptor sets `num_channels = 16`, 40-bit addressing, `has_addr_hi_reg = true`, channel interrupt mask and shift values, MC address high mask, and error status type mask.
- The descriptor reuses `tegra186_mc_ops`, `tegra_mc_icc_ops`, `tegra20_mc_regs`, and `tegra30_mc_irq_handlers`.

## Control flow

The file has no local functions beyond static data definitions. Runtime control flow enters through the common MC probe, which selects `tegra194_mc_soc`, then invokes the Tegra186 operations referenced by `.ops`. Those operations map resources, populate child devices, apply SID overrides for IOMMU clients, and restore SIDs on resume. Interrupt handling and register interpretation are delegated through the handler and register-layout pointers in the descriptor.

## Dependencies

Tegra194 constants come from `dt-bindings/memory/tegra194-mc.h`. Shared MC structure definitions and symbols come from `soc/tegra/mc.h` and local `mc.h`. This file depends on `tegra186_mc_ops` being linked into the same driver build and on the common Tegra MC framework understanding the descriptor fields.

## Integration points

The client table is the bridge between device-tree memory-client IDs, IOMMU stream IDs, and MC error decoding. The ICC operations pointer connects Tegra194 clients to the generic Tegra MC interconnect provider. The 16-channel metadata and channel interrupt bit shift integrate with the shared interrupt handler's per-channel status decoding. Reusing Tegra186 operations means Tegra194 follows the same child-device and SID override behavior as Tegra186.

## Risks

Because this is a dense static table, the main risk is stale or incorrect SID offsets for individual clients. A wrong client entry can route DMA through the wrong stream ID or make MC errors report a misleading client. The file relies on Tegra186 operations being valid for Tegra194 resource naming and register layout assumptions. Interrupt mask changes have broad impact because they affect which MC faults get surfaced to the kernel.

## Test/build signals

Build coverage should include `CONFIG_ARCH_TEGRA_194_SOC` and IOMMU support. Runtime validation should check that the MC core binds with 16 channels, EMC child devices populate, IOMMU-backed devices receive expected stream IDs, and MC errors decode to sensible client names. Interconnect tests should ensure Tegra MC ICC requests aggregate through the generic `tegra_mc_icc_ops` path.
