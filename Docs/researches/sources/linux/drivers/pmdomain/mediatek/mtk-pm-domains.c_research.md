# Research: sources/linux/drivers/pmdomain/mediatek/mtk-pm-domains.c

## Purpose
This is the generic MediaTek SCPSYS power-domain controller for newer `*-power-controller` bindings. It consumes SoC-specific tables from the included `mt*-pm-domains.h` headers and registers genpd providers for direct-control and hardware-voter MTCMOS domains.

## Important APIs/Data Structures
`struct scpsys_domain` wraps `generic_pm_domain` with direct or HWV table pointers, clocks, subsystem clocks, optional regulator, and backpointer. `struct scpsys` owns the base regmap, SoC data, indexed bus-protection regmaps, onecell data, and domain array. Important functions include `scpsys_power_on/off()`, `scpsys_hwv_power_on/off()`, SRAM helpers, bus-protection helpers, RTFF/modem power-sequence helpers, `scpsys_add_one_domain()`, `scpsys_add_subdomain()`, and bus-protection discovery helpers.

## Control Flow
Probe obtains matched `scpsys_soc_data`, allocates a onecell provider sized for direct plus HWV domains, gets the parent syscon regmap, resolves access controllers through either the modern `access-controllers` property or legacy phandles, then walks available child nodes. Each child creates a genpd from its `reg` ID, resolves optional supply and clocks, powers it on unless marked keep-default-off, initializes genpd, and recursively adds subdomains. Finally probe registers the OF onecell provider.

## Dependencies
The driver depends on syscon/regmap parent nodes, OF child-domain layout, genpd, clocks, optional regulators, MediaTek infracfg/access-controller regmaps, SMCCC for secure infra power control, and SoC data headers for register masks and capabilities.

## Integration Points
Compatible strings map to MT6735, MT6795, MT6893, MT8167, MT8173, MT8183, MT8186, MT8188, MT8189, MT8192, MT8195, MT8196 direct, MT8196 HWV SCP/HFRP, and MT8365 data. Child DT nodes supply `reg`, clocks, clock names, regulators, and hierarchy. Capability bits translate table data into genpd flags and special sequencing for active wakeup, always-on, default-off, SRAM isolation, strict bus protection, external buck isolation, RTFF, modem, and hardware-voter control.

## Risks
The driver has many hardware-ordering branches; wrong table flags or DT access-controller order can cause timeouts or interconnect hangs. Clock parsing assumes names with `-` are subsystem clocks and that clock order matches the split counts. Cleanup uses direct-domain power-off checks and may not fully match HWV semantics if called on HWV domains. Legacy bus-protection discovery is compatibility-sensitive.

## Test/Build Signals
Build signal is successful `CONFIG_MTK_SCPSYS_PM_DOMAINS` compilation with all included headers. Runtime signals are matched compatible data, correct access-controller count, successful onecell provider registration, no `undefined domain id` errors, no SRAM/protection/HWV ACK timeouts, and stable suspend/runtime-PM behavior for consumers.
