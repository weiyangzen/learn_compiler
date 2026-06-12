# Research: sources/linux/drivers/memory/tegra/tegra186.c

## Purpose

This file supplies Tegra186 memory-controller support and the Tegra186 SoC descriptor. It maps per-channel and broadcast register regions, populates EMC child devices, manages stream-ID override registers for IOMMU-aware clients, and exports `tegra186_mc_soc` for the shared Tegra MC driver.

## Important APIs/data structures

- `tegra186_mc_probe()` maps the broadcast and per-channel MC register regions, handling newer device-tree layouts where the SID region may be absent.
- `tegra186_mc_remove()` depopulates child devices created under the MC node.
- `tegra186_mc_client_sid_override()` programs a memory client's SID override register when secure firmware allows it.
- `tegra186_mc_probe_device()` reads a device's IOMMU stream ID and matches its `interconnects` phandle entries back to MC clients, then applies SID overrides.
- `tegra186_mc_resume()` reapplies default client SIDs after system resume.
- `tegra186_mc_ops` wires those hooks into the shared MC framework.
- `tegra186_mc_clients`, `tegra186_mc_intmasks`, and `tegra186_mc_soc` provide static client, interrupt, and SoC data.

## Control flow

During MC probe, the code decides whether the first mapped resource is already the broadcast region or whether a named `"broadcast"` resource must be mapped separately after finding a named `"sid"` resource. It then allocates channel register pointers for `soc->num_channels`, maps resources named `ch0`, `ch1`, and so on, and calls `of_platform_populate()` so child devices such as EMC can bind. For device attach, the probe-device hook only acts when IOMMU APIs are enabled and a stream ID is available; it walks device-tree interconnect references, finds matching MC client IDs, and writes the low SID bits to per-client override registers. Resume iterates all clients and restores table-defined SIDs.

## Dependencies

The file uses Linux I/O, IOMMU, OF, and platform APIs plus `soc/tegra/mc.h` and local `mc.h`. Tegra186 memory client and SID constants come from `dt-bindings/memory/tegra186-mc.h` when `CONFIG_ARCH_TEGRA_186_SOC` is enabled. It references shared MC register layouts and interrupt handlers such as `tegra20_mc_regs` and `tegra30_mc_irq_handlers`.

## Integration points

The exported `tegra186_mc_ops` is reused by later SoCs, including Tegra194 in another listed file. Child population connects this MC driver to separate EMC platform drivers under the MC node. SID override logic integrates the MC client table with IOMMU stream-ID assignment and device-tree `interconnects` relationships. The `tegra186_mc_soc` descriptor tells the MC core there are four channels, 40 address bits, generalized interrupt masks, channel interrupt bit placement, and high-address error decoding support.

## Risks

SID override is constrained by secure firmware; if write access is disabled, the driver silently leaves the firmware setting in place. The code assumes interconnect argument zero corresponds to a memory-client ID for MC phandles. Device-tree resource naming is critical: missing per-channel resources cause probe failure, while missing broadcast resources are tolerated only in a specific compatibility path. The client table is large and register-offset driven, so any wrong SID security or override offset causes hard-to-debug DMA/IOMMU faults.

## Test/build signals

Compile with `CONFIG_ARCH_TEGRA_186_SOC` and IOMMU enabled to cover the client table and SID override code. Runtime signals include successful mapping of broadcast and `chN` resources, child EMC device population, absence of SID override warnings, and correct IOMMU stream IDs for devices using MC interconnect phandles. Suspend/resume testing should verify SIDs are restored and DMA-capable devices continue to access memory after resume.
