# Research: sources/linux/drivers/pmdomain/mediatek/mt6735-pm-domains.h

## Purpose
This header supplies MT6735 power-domain data for the generic MediaTek SCPSYS PM-domain driver. It is table-only platform data, not a standalone driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt6735[]` maps binding IDs to seven domains: `md1`, `conn`, `dis`, `mfg`, `isp`, `vde`, and `ven`. Each entry provides status masks, SPM control offsets, SRAM power-down and acknowledge bits, and optional bus-protection configuration. `mt6735_scpsys_data` exports the array and domain count as `struct scpsys_soc_data`.

## Control Flow
There are no functions. At compile time this header is included by `mtk-pm-domains.c`; at runtime that driver selects `mt6735_scpsys_data` for compatible `mediatek,mt6735-power-controller` and indexes this array by each child node's `reg` value.

## Dependencies
The table depends on `mtk-pm-domains.h` definitions, common SPM register offsets, `PWR_STATUS_*` masks, `BUS_PROT_INFRA_UPDATE_TOPAXI()`, and binding constants from the included MT6735 power dt-binding visible to the including driver.

## Integration Points
The domain order must match DT binding IDs. Bus protection points at the infra access-controller regmap resolved by the generic driver. The `md1` and `conn` entries exercise modem/connectivity-style domains while media/GPU domains use shared SPM status and SRAM fields.

## Risks
A wrong status bit, SRAM ack mask, or bus-protection bit can hang the genpd power sequence. Empty or mismatched binding IDs are detected only indirectly by the generic driver's `sta_mask == 0` validation. Because this is included into a C file, symbol names must remain unique among SoC tables.

## Test/Build Signals
Build signal is successful compilation of `mtk-pm-domains.o` with this header included. Runtime signal is successful probe of `mediatek,mt6735-power-controller` with seven addressable onecell domains and clean power on/off transitions for DT consumers.
