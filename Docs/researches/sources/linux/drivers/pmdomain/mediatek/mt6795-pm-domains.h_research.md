# Research: sources/linux/drivers/pmdomain/mediatek/mt6795-pm-domains.h

## Purpose
This header provides MT6795 domain tables for the newer generic MediaTek SCPSYS PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt6795[]` describes `vdec`, `venc`, `isp`, `mm`, `mjc`, `audio`, `mfg_async`, `mfg_2d`, and `mfg`. Entries carry SPM control offsets, power-status masks, SRAM masks, and bus protection for `mm` and `mfg`. `scpsys_bus_prot_blocks_mt6795[]` identifies the access-controller block ordering. `mt6795_scpsys_data` publishes the table and count.

## Control Flow
The header has no executable flow. `mtk-pm-domains.c` includes it, matches `mediatek,mt6795-power-controller`, then creates genpds for DT child nodes by indexing `scpsys_domain_data_mt6795[]`.

## Dependencies
It depends on the shared `struct scpsys_domain_data`, SPM offset macros, power-status macros, and bus-protection helper macros. DT binding constants define the array indices consumed by child `reg` properties.

## Integration Points
The table integrates MT6795 with `scpsys_power_on()`/`scpsys_power_off()` in `mtk-pm-domains.c`. `mm` and `mfg` bus protection interacts with the infra access-controller regmap, and GPU subdomains rely on DT hierarchy because this header only defines flat data.

## Risks
MT6795 overlaps with older `mtk-scpsys.c` support patterns, so care is needed to use the right compatible and binding set. Incorrect bus-protection ordering or status masks can cause timeouts during genpd power transitions. Table-only changes need DT and binding review because compile success cannot validate hardware sequencing.

## Test/Build Signals
Successful `mtk-pm-domains.o` compilation is the build signal. Runtime validation is probe of `mediatek,mt6795-power-controller`, genpd registration for all nine domains, and no SRAM or bus-protection poll timeouts under domain consumer activity.
