# Research: sources/linux/drivers/pmdomain/mediatek/mt8183-pm-domains.h

## Purpose
This header supplies MT8183 direct-control power-domain data for the generic MediaTek PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8183[]` describes domains `audio`, `conn`, `mfg_async`, `mfg`, `mfg_core0`, `mfg_core1`, `mfg_2d`, `disp`, `cam`, `isp`, `vdec`, `venc`, `vpu_top`, `vpu_core0`, and `vpu_core1`. Entries include SRAM masks, bus-protection arrays, domain-supply capabilities for MFG, and SRAM isolation for VPU cores. `scpsys_bus_prot_blocks_mt8183[]` and `mt8183_scpsys_data` complete the SoC export.

## Control Flow
The header has no functions. At runtime `mtk-pm-domains.c` chooses `mt8183_scpsys_data`, creates genpds for child nodes, and uses this table to drive power acknowledgements, SRAM power, bus-protection release, and optional supplies.

## Dependencies
It depends on shared `mtk-pm-domains.h` structures and macros, MT8183 power binding IDs, common SPM status masks, and access-controller phandles in DT.

## Integration Points
GPU domains with `MTK_SCPD_DOMAIN_SUPPLY` integrate with per-domain regulators. Camera, display, ISP, VPU, and video domains integrate through multi-step bus-protection sequences and SRAM isolation. DT nesting supplies subdomain ordering not represented directly in the C array.

## Risks
VPU SRAM isolation and GPU supplies add sequencing sensitivity. Missing or misordered access-controller phandles can break unrelated multimedia paths. If a DT references an unpopulated ID, the generic driver's `sta_mask` validation catches it, but not semantic mask errors.

## Test/Build Signals
Successful build of `mtk-pm-domains.o` validates compile-time inclusion. Runtime signals include probe of `mediatek,mt8183-power-controller`, successful regulator acquisition where needed, and clean multimedia/GPU power transitions without SRAM ack or bus-protection timeouts.
