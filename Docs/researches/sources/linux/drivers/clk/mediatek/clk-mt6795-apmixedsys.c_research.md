# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-apmixedsys.c

## Purpose
This file registers the MT6795 apmixedsys clock provider, centered on PLL setup, FHCTL-backed PLL frequency hopping metadata, and one extra `ref2usb_tx` clock. It also performs a hardware-specific MD1 power-path bring-up sequence after provider registration.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` declares the ARM, main, univ, MM, MSDC, VENC, TVD, MPLL, VCODEC, and APLL PLLs.
- `struct mtk_pllfh_data pllfhs[]` associates several PLLs with FHCTL descriptors parsed from DT.
- `clk_mt6795_apmixed_setup_md1()` toggles bits in `REG_AP_PLL_CON7` to enable internal MD1 resources.
- `clk_mt6795_apmixed_probe()` performs the full registration flow.
- `clk_mt6795_apmixed_remove()` explicitly unregisters the provider, `ref2usb_tx`, and PLL/FHCTL registrations.

## Control flow
Probe maps the hardware registers with `devm_platform_ioremap_resource()`, allocates onecell storage, parses FHCTL configuration using `fhctl_parse_dt()`, and registers PLLs through `mtk_clk_register_pllfhs()`. It then registers a separate `ref2usb_tx` clock derived from `clk26m`, stores it in the onecell array, and publishes the provider with `of_clk_add_hw_provider()`. After provider registration it runs the MD1 setup helper to clear power-isolation related bits and avoid modem-side instability. Error handling unwinds in reverse order by removing `ref2usb_tx`, unregistering PLL/FH entries, and freeing clock data.

## Dependencies
The file depends on the MediaTek PLL framework, the FHCTL helpers from `clk-fhctl.h` and `clk-pllfh.h`, Linux platform-device APIs, and the MT6795 clock binding header. It also assumes the device tree provides a compatible FHCTL node string `mediatek,mt6795-fhctl`.

## Integration points
This provider exports the PLL roots that the MT6795 topckgen, infra, pericfg, and multimedia clock drivers reference by name. The explicit `ref2usb_tx` clock is an integration point for USB PHY logic. The MD1 initialization is a board-wide side effect rather than a pure clock export, so this driver also participates in modem stability during bring-up.

## Risks
The MD1 setup sequence writes raw register bits outside pure clock registration, so register layout drift would have system-wide impact. FHCTL configuration depends on a separate DT-described node and on aligned PLL IDs; if the parse data mismatches the local `pllfhs[]` array, dynamic PLL control could fail. The probe path is more complex than the simple descriptor-based clock drivers and is therefore easier to regress.

## Test and build signals
Build validation comes from successful compilation against FHCTL helper APIs and the MT6795 dt-binding IDs. Runtime signals are successful provider registration, no error from `ref2usb_tx` registration, and stable boot behavior for modem-related paths after the MD1 setup step. Remove-path coverage also matters because this file has explicit unregister logic rather than relying only on `devm`.
