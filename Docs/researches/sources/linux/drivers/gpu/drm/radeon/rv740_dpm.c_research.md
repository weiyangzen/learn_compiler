# Research: sources/linux/drivers/gpu/drm/radeon/rv740_dpm.c

## Purpose
This file supplies RV740-specific DPM helpers for the shared RV7xx DPM path. RV740 has different SPLL/MPLL encoding from RV730/RV770 and GDDR5-specific memory-clock behavior, so this file packs those register values into SMC state tables and controls RV740 memory spread spectrum.

## Important APIs/Data Structures
Important APIs are `rv740_get_decoded_reference_divider`, `rv740_get_dll_speed`, `rv740_populate_sclk_value`, `rv740_populate_mclk_value`, `rv740_read_clock_registers`, `rv740_populate_smc_acpi_state`, `rv740_enable_mclk_spread_spectrum`, and `rv740_get_mclk_frequency_ratio`. The local `struct dll_speed_setting` table maps memory data-rate ranges to DLL speed codes. The code fills `RV770_SMC_SCLK_VALUE`, `RV7XX_SMC_MCLK_VALUE`, and `RV770_SMC_STATETABLE` fields from `pi->clk_regs.rv770`.

## Control Flow
SCLK population uses ATOM engine PLL dividers, computes a fixed-point feedback divider, sets SCLK muxing, and optionally writes engine spread-spectrum fields. MCLK population gets memory PLL dividers, maps feedback divider to IBIAS, programs AD and optional DQ PLL controls, optionally computes memory spread-spectrum values, computes DLL speed from memory type and target clock, and stores big-endian register images. ACPI-state population copies the initial state, selects ACPI/minimum voltage, puts MPLL/SPLL-related fields into low-power reset/bypass settings, clears the active clocks, duplicates level zero, and fills MVDD with the low-power value.

## Dependencies
The file depends on `rv740d.h`, shared RV7xx/R600 DPM declarations, ATOM BIOS clock/spread-spectrum helpers, `rv770_map_clkf_to_ibias`, `rv770_populate_vddc_value`, `rv770_populate_mvdd_value`, and Radeon register access macros.

## Integration Points
`rv770_dpm.c` dispatches to this file for `CHIP_RV740` SCLK/MCLK packing, clock-register snapshots, ACPI SMC state construction, and GDDR5 strobe/EDC support. `rv740_enable_mclk_spread_spectrum` is called from the RV770 spread-spectrum enable/disable path.

## Risks
Reference divider decoding rejects unknown encoded values and returns `-EINVAL` during MCLK packing when spread spectrum needs a decoded divider. The checked source contains an apparent duplicated `else` in the GDDR5 DQ VCO-mode branch, which is a compile-risk unless hidden by local patching or preprocessing not shown in this file. DLL speed mapping has a conservative fallback for high clocks, and GDDR5 strobe/EDC thresholds must match board memory capabilities.

## Test/Build Signals
A successful Radeon build for RV740 is the first signal, especially around the suspicious duplicated `else`. Runtime signals include SMC table initialization succeeding, stable RV740 GDDR5 memory clock transitions, correct memory spread-spectrum enable through `MPLL_CNTL_MODE`, and no errors from invalid reference-divider decoding.
