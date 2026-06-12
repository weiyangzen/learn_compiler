# Research: sources/linux/drivers/pmdomain/mediatek/mt8365-pm-domains.h

## Purpose
This header supplies MT8365 power-domain data for the generic MediaTek SCPSYS PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8365[]` describes `mm`, `venc`, `audio`, `conn`, `mfg`, `cam`, `vdec`, `apu`, and `dsp`. Entries include status masks, control offsets, SRAM bits, bus-protection arrays, active-wakeup/default-off flags, and strict bus-protection for `mm`. `mt8365_scpsys_data` exports the table and count.

## Control Flow
The header has no functions. The generic driver matches `mediatek,mt8365-power-controller`, uses child-node `reg` IDs to index this table, and applies direct-control power sequencing.

## Dependencies
It depends on shared SCPSYS structures, MT8365 binding IDs, common SPM status macros, and DT access-controller/regmap availability. Strict bus-protection relies on the generic driver's alternate clock/protection ordering.

## Integration Points
The table links display/media, connectivity, GPU, camera, APU, and DSP devices to genpd. `mm` uses `MTK_SCPD_STRICT_BUS_PROTECTION | MTK_SCPD_HAS_INFRA_NAO`, so it integrates with both standard infra and infra-nao protection handling. `conn` is active-wakeup and default-off.

## Risks
Strict bus protection makes ordering more sensitive than simpler SoCs. APU/DSP status masks use raw `BIT()` values rather than common names, which can hide binding or register mistakes. Default-off connectivity behavior must align with consumers and firmware.

## Test/Build Signals
Build signal is successful compilation through `mtk-pm-domains.o`. Runtime signals are clean MT8365 probe, expected access-controller mapping, and successful power cycling of display/video/audio/connectivity/GPU/APU/DSP domains.
