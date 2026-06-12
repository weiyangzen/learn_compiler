# Research: sources/linux/drivers/pmdomain/mediatek/mt8167-pm-domains.h

## Purpose
This header provides MT8167 SCPSYS data for the generic MediaTek PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8167[]` describes seven domains: `mm`, `vdec`, `isp`, `mfg_async`, `mfg_2d`, `mfg`, and `conn`. It defines MT8167-specific status bits for `mfg_2d` and `mfg_async`, uses common SPM offsets for the rest, and exports `mt8167_scpsys_data`.

## Control Flow
The file contains no functions. `mtk-pm-domains.c` includes it, matches `mediatek,mt8167-power-controller`, and instantiates domains from DT child nodes whose `reg` IDs index the array.

## Dependencies
It depends on shared SCPSYS data structures, common SPM constants, MediaTek binding IDs, and infra bus-protection macros. The generic driver supplies register access, clock handling, genpd registration, and cleanup.

## Integration Points
`mm`, `mfg_async`, and `conn` include bus-protection configuration, while the media/GPU domains integrate through SRAM and status bits. Capability flags such as active wakeup are translated by the generic driver into genpd flags.

## Risks
The special MT8167 MFG status bits sit outside the common status-mask set, so they are easy to confuse with MT8173 values. Missing DT child hierarchy can flatten GPU relationships. Bus-protection and SRAM ack mistakes manifest as probe or runtime power-transition timeouts.

## Test/Build Signals
Compilation of `mtk-pm-domains.o` checks syntax and symbol availability. Runtime validation is successful registration of all MT8167 domains and clean transitions under display, video, GPU, and connectivity consumers.
