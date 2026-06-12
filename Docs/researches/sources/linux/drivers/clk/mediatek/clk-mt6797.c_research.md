# Research: sources/linux/drivers/clk/mediatek/clk-mt6797.c

## Purpose
This is the main MT6797 root clock driver. It handles topckgen registration, infracfg registration with an unusual early boot provider path, and apmixedsys PLL registration for the SoC-wide parent tree.

## Important APIs and data structures
- `struct mtk_fixed_factor top_fixed_divs[]` defines the large derived parent tree used by top muxes.
- `struct mtk_composite top_muxes[]` describes the top register-backed mux tree.
- `struct mtk_gate infra_clks[]` and `struct mtk_fixed_factor infra_fixed_divs[]` define the infra provider contents.
- `static struct clk_hw_onecell_data *infra_clk_data` stores shared infra state used by both early and normal initialization.
- `mtk_infrasys_init_early()` is bound with `CLK_OF_DECLARE_DRIVER()` for early factor-only provider setup.
- `mtk_infrasys_init()`, `mtk_topckgen_init()`, and `mtk_apmixedsys_init()` are the later platform-driver probe functions.
- `struct mtk_pll_data plls[]` defines the apmixed PLL roots.

## Control flow
At very early OF init time, `CLK_OF_DECLARE_DRIVER(mtk_infra, "mediatek,mt6797-infracfg", ...)` allocates shared infra clock storage, pre-fills entries with `-EPROBE_DEFER`, registers only the fixed infra factors, and publishes an early provider. Later, the arch-init platform driver matches one of three compatibles and dispatches via a function pointer from the OF match table. `mtk_topckgen_init()` maps registers, allocates onecell data, registers factors and top composites, and publishes the provider. `mtk_infrasys_init()` reuses or allocates the shared infra onecell data, converts deferred entries to `-ENOENT`, registers the full gate set plus factors, and republishes the provider. `mtk_apmixedsys_init()` allocates onecell data, registers PLLs, and publishes the provider.

## Dependencies
The file depends on Linux OF early-init support, platform-device support, the MediaTek common gate and PLL helpers, and the MT6797 clock binding header. It also depends on the onecell OF provider API behaving correctly across both early declaration and later platform-driver registration.

## Integration points
This file is the root of the MT6797 internal clock graph. All MT6797 leaf drivers in MM, IMG, VDEC, VENC, and other domains depend on names exported here. The early infracfg provider is specifically an integration point for consumers that need infra clocks before normal platform probing completes.

## Risks
The shared `infra_clk_data` lifecycle is the main special-case risk: the file intentionally publishes an incomplete early provider and later upgrades it. Mistakes there can leave stale `ERR_PTR` entries or duplicate provider state. The comment that some clocks intentionally report a rate of zero indicates semantic expectations outside ordinary fixed-rate modeling, which can confuse generic rate-sensitive code. The file also contains multiple large parent arrays, so string and index consistency is critical.

## Test and build signals
Good signals include successful compilation of both `CLK_OF_DECLARE_DRIVER` and normal platform-driver paths, successful early resolution of infra clocks needed before full probe, and later successful resolution of top, infra, and apmixed clocks by downstream clients. Boot logs without repeated defer loops for infra consumers are especially relevant.
