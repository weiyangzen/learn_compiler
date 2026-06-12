# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.c

## Purpose
`ras_umc_v12_0.c` implements UMC v12 address conversion and bad-page record translation. It maps MCA error addresses and IPID fields to SOC physical addresses, expands retired rows into PFNs across NPS-dependent flip bits, converts EEPROM records for current NPS mode, and translates between SOC PA and bank address forms.

## Important APIs/Data Structures
The exported ops table is `ras_umc_func_v12_0`. Internal tables include `umc_v12_0_channel_idx_tbl` and `umc_v12_0_ma2na_mapping`. Important helpers compute XOR parity, NPS flip bits, row PA, bad pages in a row, MCA-to-PA conversion, bank-to-NPS address conversion, EEPROM record conversion, SOC PA to bank, bank to SOC PA, and IPID parsing.

## Control Flow
Bank-to-record flow extracts MCA address and IPID fields from `ras_bank_ecc`, converts MCA to PA either through PSP TA or local v12 logic, clears row-retire flip bits, fills `eeprom_umc_record`, optionally uses firmware timestamp, and logs all PFNs in the row. Record-to-current-NPS flow either reuses packed PFN/NPS or reconverts from MCA address. SOC PA/bank translation uses bitfield macros and channel hash reversal/application.

## Dependencies
It depends on `ras.h`, `ras_umc.h`, `ras_core_status.h`, `ras_umc_v12_0.h`, PSP TA command support, firmware EEPROM support, device system info, and UMC/NBIO current NPS state.

## Integration Points
Selected by `ras_umc.c` for UMC 12.0.0 and 12.5.0. Firmware EEPROM indexed reads use its `mca_ipid_parse` callback. Core address translation APIs call its PA/bank translation methods through generic UMC dispatch.

## Risks
Address translation is hardware-specific and dense with bitfield/hash assumptions. NPS1/2/4/8 are supported in conversion; unsupported modes return `-EINVAL`. HBM vs HBM3E changes flip bits. PSP TA translation and local translation must produce compatible outputs.

## Test/Build Signals
Tests should cover NPS1/2/4/8, HBM and HBM3E flip bits, invalid channel/UMC/node/socket inputs, PSP-supported and local conversion paths, row PFN expansion count, IPID parsing, SOC PA to bank round trips, and firmware record timestamp handling.
