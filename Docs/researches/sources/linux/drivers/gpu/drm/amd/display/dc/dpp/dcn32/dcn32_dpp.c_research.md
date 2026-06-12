# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.c

## Purpose
This file adapts the DCN3 DPP implementation for DCN3.2. It removes DPP-local BLNDGAM, SHAPER, and 3DLUT programming from the vtable, sets DCN3.2 line-buffer capabilities, and provides line-buffer partition calculations for both legacy scaler data and SPL scaler data.

## Important APIs and Data Structures
- `dpp32_construct` initializes a `struct dcn3_dpp` with DCN3.2 function and caps tables.
- `dscl32_spl_calc_lb_num_partitions` computes line-buffer partitions for `struct spl_scaler_data`.
- Internal `dscl32_calc_lb_num_partitions` computes line-buffer partitions for `struct scaler_data`.
- `dcn32_dpp_funcs` reuses DCN3 GAMCOR, CSC, pre-degamma, cursor, HDR, and register-state helpers, but sets BLNDGAM/SHAPER/3DLUT function pointers to `NULL`.
- `dcn32_dpp_cap` advertises float DSCL processing, `max_lb_partitions = 31`, and the DCN3.2 partition calculator.

## Control Flow
- Construction populates base context, instance, `dcn32_dpp_funcs`, `dcn32_dpp_cap`, and register metadata.
- Partition calculators choose line width as the smaller of viewport and recout width, avoid divide-by-zero by forcing width one, compute memory-line sizes with ceil division by six, select memory pool sizes by `lb_config`, account for full-viewport no-scaler cases, and clamp Y/C partitions to 32.
- Alpha-enabled paths reduce luma partitions when alpha memory is the limiting plane.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn32/dcn32_dpp.h`, `basics/conversion.h`, and `dcn30/dcn30_cm_common.h`.
- Reuses many public functions declared by `dcn30_dpp.h`.
- Depends on `enum lb_memory_config`, `struct scaler_data`, `struct spl_scaler_data`, and `struct dpp_caps`.

## Integration Points
- DCN3.2 resource construction calls `dpp32_construct`; DCN3.5 construction builds on top of it and then swaps the vtable.
- SPL paths call `dscl32_spl_calc_lb_num_partitions` when using the newer scaler programming data contract.
- Higher color-management ownership moves BLNDGAM/SHAPER/3DLUT away from DPP, reflected by null vtable entries.

## Risks
- Partition constants are hardware-specific; incorrect values can make tap validation accept unsupported scaling or reject valid modes.
- The legacy and SPL calculators duplicate logic and must remain equivalent.
- Null color-LUT function pointers are intentional for DCN3.2; callers must probe capabilities or generation before invoking them.
- Max partition clamping differs from DCN4.01, so accidental reuse across generations can underutilize or overprogram line buffer.

## Test and Build Signals
- Compile signals include vtable member compatibility and availability of reused DCN3 helper symbols.
- Runtime validation should cover line-buffer partition results for RGB, 4:2:0, alpha-enabled, full-viewport, and scaled viewports.
- Display tests should verify that color operations removed from DPP are handled by the appropriate downstream block.
