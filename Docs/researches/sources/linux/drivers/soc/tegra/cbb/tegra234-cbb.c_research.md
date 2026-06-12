# Research: sources/linux/drivers/soc/tegra/cbb/tegra234-cbb.c

## Purpose
This file implements Control Backbone 2.0 error handling for Tegra234-family and related Tegra238, Tegra241, Tegra264, and T254 fabrics. It receives fabric error notifier interrupts, decodes monitor logs, maps fabric and target IDs, reports timeout/firewall/decode/powerdown/unsupported/target errors, and integrates with OF or ACPI platform descriptions.

## Important APIs and Data Structures
`struct tegra234_cbb` embeds `struct tegra_cbb` and stores fabric metadata, mapped registers, secure IRQ, current monitor pointer, error type, mask, access address, attributes, and user bits. `struct tegra234_cbb_fabric` contains per-fabric constants: fabric ID, SError mask offset, firewall registers, initiator table, notifier offset, error table, fabric lookup list, interrupt enable mask, and status clear mask. `struct tegra234_fabric_lookup` and `struct tegra234_target_lookup` provide human-readable fabric/target mapping. Multiple enum blocks define fabric ID layouts for supported SoC families.

## Control Flow
Probe obtains fabric data from OF match data or ACPI HID/UID mapping, allocates and maps the CBB instance, resolves the secure IRQ, stores driver data, checks whether firewall settings permit CCPLEX writes to fabric registers, adds the instance to the global list, optionally masks SError by setting ERD, and registers with the shared CBB layer. On interrupt, the ISR scans the global list for a matching secure IRQ with nonzero notifier status, prints notifier and monitor information, clears errors, and WARNs when a masked in-band error originated from the CCPLEX initiator. Debugfs scans all registered fabrics and prints pending errors.

## Dependencies
The implementation depends on MMIO register access, platform IRQ APIs, OF and ACPI matching, spinlocks, debugfs support through `tegra-cbb.c`, CPU/NUMA helpers for printed context, and the shared Tegra CBB operation interface. It assumes CBB 2.0 notifier and monitor register layouts and specific firewall/ERD offsets per fabric.

## Integration Points
The CBB Makefile builds this under `CONFIG_ARCH_TEGRA_234_SOC` when `CONFIG_SOC_TEGRA_CBB` is enabled. OF compatibles bind Tegra234, Tegra238, and Tegra264 fabric variants, while ACPI HID `NVDA1070` with selected UIDs binds Tegra241/T254 fabric data. `tegra234_cbb_ops` supplies callbacks to the shared CBB core for status, clear, fault enable, error enable, interrupt enable, and debugfs display.

## Risks
The SoC data tables are extensive and encode security-sensitive register offsets; mistakes can prevent error reporting or access wrong fabric registers. Probe intentionally skips registration if firewall settings block writes, leaving that fabric without CBB reporting. Some decode paths index fabric and initiator arrays using hardware-provided IDs, so bounds checks and table completeness are important. The ISR prints detailed diagnostics while holding a spinlock and can WARN on in-band CCPLEX errors.

## Test and Build Signals
Build validation should cover OF-based Tegra234/Tegra238/Tegra264 and ACPI-based Tegra241/T254 configurations. Runtime signals include successful secure IRQ registration, error reporting enabled when firewall permits writes, decoded notifier/monitor logs for injected CBB2.0 errors, timeout target lookup for both software and hardware lookup fabrics, error clearing, and noirq resume re-enabling ERD and error reporting.
