# Research: sources/linux/drivers/pmdomain/mediatek/mt8192-pm-domains.h

## Purpose
This header supplies MT8192 SCPSYS direct-control domain data for the generic MediaTek power-controller driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8192[]` covers `audio`, `conn`, `mfg0`-`mfg6`, `disp`, `ipe`, `isp`, `isp2`, `mdp`, `venc`, `vdec`, `vdec2`, `cam`, `cam_rawa`, `cam_rawb`, and `cam_rawc`. `scpsys_bus_prot_blocks_mt8192[]` describes access-controller block order, and `mt8192_scpsys_data` exports the table and count.

## Control Flow
The header is included by `mtk-pm-domains.c`; it has no local functions. The generic driver matches `mediatek,mt8192-power-controller`, reads child `reg` IDs, and applies the common power sequencing with MT8192-specific masks and bus-protection steps.

## Dependencies
It depends on MT8192 power binding IDs, `mtk-pm-domains.h` structs and helper macros, regmap-backed access controllers, and DT clocks/regulators for any consumers that require them.

## Integration Points
The table connects MT8192's multimedia and GPU islands to genpd consumers. GPU entries use a chain of MFG domains and optional supply handling; camera/display/video/image domains integrate through extensive bus-protection settings.

## Risks
Large multimedia protection masks are fragile: a wrong bit can deadlock interconnect access or leave isolation disabled. Domain-supply flags require DT regulator availability. The generic driver only validates missing `sta_mask`, not semantic correctness of protection ordering.

## Test/Build Signals
Successful `mtk-pm-domains.o` compilation is the build signal. Runtime validation should include probe, genpd onecell registration, regulator lookup for supply-backed domains, and power-cycling camera/display/video/GPU consumers.
