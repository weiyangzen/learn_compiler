# Research: sources/linux/drivers/soc/tegra/cbb/tegra194-cbb.c

## Purpose
This file implements Control Backbone error handling for Tegra194-era NOC fabrics. It decodes illegal access reports from FlexNoC error loggers, prints transaction details, maps route IDs to initiator/target apertures, handles AXI2APB bridge errors, and registers interrupt/debugfs support through the shared Tegra CBB layer.

## Important APIs and Data Structures
The main private container is `struct tegra194_cbb`, embedding `struct tegra_cbb` and holding mapped registers, IRQs, cached errlog registers, NOC metadata, and shared AXI2APB bridge mappings. `struct tegra194_cbb_noc_data` describes a NOC instance: name, initiator IDs, aperture table, route-flow names, parser callbacks, and whether in-band errors should be masked. `struct tegra194_cbb_packet_header`, `struct tegra194_cbb_aperture`, and `struct tegra194_cbb_userbits` hold decoded error-log fields.

## Control Flow
Probe selects NOC metadata from the OF compatible, optionally masks in-band SError through `tegra194_miscreg_mask_serror()`, maps the register resource, resolves secure and optional non-secure IRQs, resolves shared AXI2APB bridges from an `nvidia,axi2apb` phandle, adds the instance to a global CBB list, and calls `tegra_cbb_register()`. Interrupt handling scans registered CBB instances, checks status, prints error logger data for matching IRQs, clears errors, and may warn for in-band CCPLEX errors. Debugfs uses the same status and print path under a mutex-like global read flow.

## Dependencies
The driver depends on platform devices, devicetree match data, MMIO register access, IRQ registration, spinlocks, debugfs through the shared CBB layer, Tegra fuse/miscreg SError masking, and the shared `<soc/tegra/tegra-cbb.h>` operations contract. It also depends on hardware-specific register layouts for three error loggers and route/user bit fields.

## Integration Points
The CBB Makefile builds this under `CONFIG_ARCH_TEGRA_194_SOC` when `CONFIG_SOC_TEGRA_CBB` is enabled. Compatible strings include `nvidia,tegra194-cbb-noc`, `aon-noc`, `bpmp-noc`, `rce-noc`, and `sce-noc`, each bound to a metadata table. The shared `tegra_cbb_register()` path provides debugfs and common registration, while `tegra194_cbb_ops` supplies status, clear, fault, stall, error enable, interrupt enable, and debugfs callbacks.

## Risks
The aperture and route lookup tables are large hardware data sets; incorrect entries produce misleading fault addresses or target names. Global sharing of AXI2APB bridge mappings relies on list state and matching phandle usage. The IRQ handler holds `cbb_lock` while printing and clearing hardware status, so long diagnostic output occurs in interrupt context. The driver uses WARN for selected in-band CCPLEX errors, which can affect system behavior under fault injection.

## Test and Build Signals
Build signals require Tegra194 and CBB support. Runtime validation includes successful probe for each compatible NOC, IRQ registration for secure/non-secure interrupts, readable `tegra_cbb_err` debugfs output, decoded CBB errors for injected illegal accesses, correct error clearing, and restored error enablement after noirq resume.
