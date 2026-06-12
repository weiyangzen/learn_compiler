# Research: sources/linux/drivers/pmdomain/mediatek/mt6893-pm-domains.h

## Purpose
This header defines MT6893 direct-control SCPSYS domain data for the generic MediaTek PM-domain driver. It covers a large mobile SoC domain set spanning connectivity, GPU, camera, display, image, audio, video, and DP blocks.

## Important APIs/Data Structures
The key table is `scpsys_domain_data_mt6893[]`, with domains including `conn`, `mfg0` through `mfg6`, `isp`, `isp2`, `ipe`, `vdec0`, `vdec1`, `venc0`, `venc1`, `mdp`, `disp`, two `audio` entries, `cam`, `cam_rawa`, `cam_rawb`, `cam_rawc`, and `dp_tx`. The header defines numerous MT6893-specific protection register offsets and masks, plus `scpsys_bus_prot_blocks_mt6893[]` and `mt6893_scpsys_data`.

## Control Flow
No functions run from this file. The generic driver selects `mt6893_scpsys_data` for `mediatek,mt6893-power-controller`, maps access controllers according to `scpsys_bus_prot_blocks_mt6893[]`, and feeds each domain's `bp_cfg`, status offsets, SRAM bits, and capabilities into the common power sequence.

## Dependencies
The header depends on `mtk-pm-domains.h`, MediaTek binding IDs, and the generic driver's direct-control flow. Its bus-protection entries assume DT supplies matching access-controller phandles in the same order as the bus-protection block array.

## Integration Points
The GPU cluster uses nested-looking MFG domain names but relies on DT child hierarchy for parent/child semantics. Many media domains have multi-step bus-protection arrays, so they integrate tightly with the generic driver's forward enable and reverse disable loops. Domain supply flags route selected GPU domains through optional `domain` regulators.

## Risks
The domain set is dense and mask-heavy; transposed protection steps or wrong access-controller order can stall unrelated subsystems. Duplicate display names such as the two `audio` entries may complicate debug logs even if binding IDs distinguish them. Default-off capability use must match boot firmware expectations.

## Test/Build Signals
Build signal is successful inclusion in `mtk-pm-domains.o`. Runtime signals include clean probe of `mediatek,mt6893-power-controller`, correct access-controller count, successful GPU/media power cycling, and no `Cannot get access controllers` or bus-protection timeout errors.
