# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.h

## Purpose

This header defines the public DCN 4.01 resource interface and the runtime register-list macros used to initialize DCN401 block register tables. It is broader than the DCN351/DCN36 headers because DCN401 exposes additional resource callbacks and centralizes many DCN401 register-list definitions for block constructors.

## Important APIs and Data Structures

`struct dcn401_resource_pool` embeds `struct resource_pool base`, and `TO_DCN401_RES_POOL(pool)` downcasts from the generic base to the containing DCN401 pool. `dcn401_create_resource_pool()` is the factory for DCN401 ASIC initialization.

The header declares public helpers implemented in `dcn401_resource.c`: `dcn401_patch_unknown_plane_state()`, `dcn401_validate_bandwidth()`, `dcn401_prepare_mcache_programming()`, `dcn401_get_default_tiling_info()`, `dcn401_get_vstartup_for_pipe()`, and `dcn401_get_power_profile()`. These APIs expose DCN401-specific tiling defaults, bandwidth validation, MCache preparation, startup timing, and power-profile selection to other Display Core code.

Register-list macros include `HUBP_REG_LIST_DCN401_RI`, `ABM_DCN401_REG_LIST_RI`, `VPG_DCN401_REG_LIST_RI`, `SE_DCN4_01_REG_LIST_RI`, `LE_DCN401_REG_LIST_RI`, `DPP_REG_LIST_DCN401_COMMON_RI`, `OPP_REG_LIST_DCN401_RI`, `DSC_REG_LIST_DCN401_RI`, `MPC_DWB_MUX_REG_LIST_DCN4_01_RI`, `MPC_OUT_MUX_COMMON_REG_LIST_DCN4_01_RI`, `MPC_OUT_MUX_REG_LIST_DCN4_01_RI`, `OPTC_COMMON_REG_LIST_DCN401_RI`, `HUBBUB_REG_LIST_DCN4_01_RI`, and `DCCG_REG_LIST_DCN401_RI`. These lists cover surface addressing, VM, flip, TTU, cursor, DMDATA, MALL/MCache, ABM, VPG power, HDMI/DP stream encoding, link encoding, color/scaler/sharpener DPP registers, OPP formatting, DSC PPS/error/status registers, MPC muxing, timing generator/ODM, HUBBUB arbitration/watermarks/VM faults/SDPIF/memory power, and DCCG DTO/clock-gating registers.

## Control Flow

The header has no executable code. Runtime behavior appears when `dcn401_resource.c` expands these macros under locally defined `SR`, `SRI_ARR`, `DCCG_SRII`, and related register-construction macros to produce static register descriptor tables. External callers invoke the declared helper functions through direct calls or via the `resource_funcs` callback table installed during resource construction.

## Dependencies

The header includes `core_types.h`, `dcn32/dcn32_resource.h`, and `dcn401/dcn401_hubp.h`. The register-list macros depend on expansion-site definitions for register descriptor macros and on lower-level list macros such as `VPG_DCN3_REG_LIST_RI`, `LE_DCN3_REG_LIST_RI`, `OPP_REG_LIST_DCN10_RI`, `OPP_DPG_REG_LIST_RI`, and DCN3 MPC list macros.

## Integration Points

This header integrates DCN401 with ASIC resource creation, mode validation, DML2.1/MCache preparation, DCN4 tiling defaults, pipe startup timing, and power-profile reporting. The register-list macros are integration contracts with DCN401 block implementation headers and constructors: each block expects the generated register table layout to match its register struct, shifts, and masks.

## Risks

The largest risk is register-list drift. The macros are long, manually curated lists; duplicated entries, missing entries, ordering mismatches with register structs, or wrong block prefixes can cause subtle programming failures. Because the macros require expansion-site helpers, they are not self-contained and can break if included under the wrong macro environment. The public helper declarations must stay synchronized with `dcn401_resource.c` and with callback-table expectations. Downcasting through `TO_DCN401_RES_POOL()` is only valid for pools allocated as `struct dcn401_resource_pool`.

## Test and Build Signals

Build signals include successful expansion of all register-list macros in `dcn401_resource.c`, correct linkage of every declared DCN401 helper, and no struct initializer mismatches for block register tables. Runtime signals include successful DCN401 resource construction, correct HUBP/DPP/OPTC/HUBBUB/DCCG register programming, working MCache preparation, expected default GFX address tiling, valid SubVP/cursor bandwidth behavior, and correct vstartup/power-profile data returned through the exported helpers.
