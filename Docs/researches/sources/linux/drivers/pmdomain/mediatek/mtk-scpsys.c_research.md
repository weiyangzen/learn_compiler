# Research: sources/linux/drivers/pmdomain/mediatek/mtk-scpsys.c

## Purpose
This is the older built-in MediaTek SCPSYS driver for compatibles such as `mediatek,mt2701-scpsys`, `mt2712-scpsys`, `mt6797-scpsys`, `mt7622-scpsys`, `mt7623a-scpsys`, and `mt8173-scpsys`. It embeds its SoC domain data directly in the C file and registers genpd onecell providers.

## Important APIs/Data Structures
`struct scp_domain_data` stores domain name, status mask, control offset, SRAM masks, a single bus-protection mask, clock IDs, and capability bits. `struct scp_domain` embeds `generic_pm_domain` with clocks, optional supply, and table pointer. `struct scp` owns MMIO base, infracfg regmap, domain arrays, and control status offsets. `struct scp_soc_data` groups per-SoC domains, subdomains, status registers, and bus-protection update mode.

## Control Flow
Probe selects `scp_soc_data`, initializes the controller through `init_scp()`, powers on and registers all domains in `mtk_register_power_domains()`, then adds static subdomain links. Domain power-on enables regulators and clocks, sets `PWR_ON` bits, waits for both status registers, clears clock-disable and isolation, asserts reset, enables SRAM, and clears bus protection. Power-off reverses bus protection, SRAM, isolation/reset/clock/power bits, waits for off ack, and disables clocks/regulators.

## Dependencies
The driver depends on MMIO resources, the `infracfg` syscon phandle, clocks named by `clk_names[]`, optional regulators named after domains, genpd, and MediaTek infracfg helper APIs. It uses dt-binding IDs for MT2701, MT2712, MT6797, MT7622, MT7623A, and MT8173.

## Integration Points
The OF compatible selects embedded domain arrays and subdomain relationships. `of_genpd_add_provider_onecell()` exposes domains to consumers. Bus protection integrates through `mtk_infracfg_set_bus_protection()` and `mtk_infracfg_clear_bus_protection()`, with SoC-specific update mode.

## Risks
This driver has less flexible bus-protection modeling than `mtk-pm-domains.c`; it supports one protection mask per domain. `mtk_register_power_domains()` cannot unwind provider registration failures and comments that domains must remain valid. MT8173 appears both here and in newer header-driven form, so compatible choice matters. Partial status bits return `-EINVAL` during polling, making transient hardware states significant.

## Test/Build Signals
Build with `CONFIG_MTK_SCPSYS`. Runtime signals are successful probe for each older compatible, a registered onecell provider, expected subdomain additions, no infracfg lookup failures, and clean power transitions for display, media, networking, audio, USB, and MFG domains represented by each SoC table.
