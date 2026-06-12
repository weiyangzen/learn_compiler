# Research: sources/linux/drivers/pmdomain/mediatek/mt8173-pm-domains.h

## Purpose
This header adapts MT8173 to the newer generic SCPSYS PM-domain driver, separate from the older embedded MT8173 table in `mtk-scpsys.c`.

## Important APIs/Data Structures
`scpsys_domain_data_mt8173[]` contains `vdec`, `venc`, `isp`, `mm`, `venc_lt`, `audio`, `usb`, `mfg_async`, `mfg_2d`, and `mfg`. `scpsys_bus_prot_blocks_mt8173[]` lists bus-protection controller blocks. `mt8173_scpsys_data` exports the domains and count to the common driver.

## Control Flow
There is no local executable flow. The generic driver selects this data for `mediatek,mt8173-power-controller`, builds genpds from DT child nodes, and applies the common direct-control sequence using this file's status, SRAM, and protection fields.

## Dependencies
The file relies on `mtk-pm-domains.h`, MT8173 dt-binding IDs, common SPM offset/status macros, and infra bus-protection definitions. It must stay consistent with the compatible handled by `mtk-pm-domains.c`.

## Integration Points
The table is a bridge for platforms using the newer `*-power-controller` binding. Older platforms may still use `mediatek,mt8173-scpsys` through `mtk-scpsys.c`. Display and GPU bus-protection masks integrate with access-controller regmaps resolved by the generic driver.

## Risks
Maintaining two MT8173 representations increases drift risk. Parent/child GPU relationships are not encoded here, so DT hierarchy must be correct. Incorrect migration between old and new compatibles could change initial power-on behavior and genpd flags.

## Test/Build Signals
Build signal is successful `mtk-pm-domains.o` compilation. Runtime signals are successful probe on the newer MT8173 compatible, registered ten-domain onecell provider, and expected power sequencing for display, video, USB, audio, and MFG domains.
