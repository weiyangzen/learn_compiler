# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.h

## Purpose

This header declares the DCN 3.5 resource-pool public interface and defines DCN 3.5 runtime register-list macros. It is the paired contract for `dcn35_resource.c`, exposing resource-pool creation, unknown-plane patching, bandwidth bounding-box update, and many register initializer lists used during hardware block construction.

## Important APIs/Data Structures

- `DCN3_5_VMIN_DISPCLK_HZ` defines the DCN 3.5 vmin display-clock constant.
- `TO_DCN35_RES_POOL(pool)` converts a generic `struct resource_pool *` into `struct dcn35_resource_pool *`.
- `extern struct _vcs_dpi_ip_params_st dcn3_5_ip` and `extern struct _vcs_dpi_soc_bounding_box_st dcn3_5_soc` expose DCN 3.5 DML IP and SoC bounding-box definitions.
- `dcn35_patch_unknown_plane_state` patches incomplete plane state with DCN 3.5 expectations.
- `struct dcn35_resource_pool` embeds `struct resource_pool base`.
- `dcn35_create_resource_pool` is the public constructor for DCN 3.5 resource pools.
- `dcn35_update_bw_bounding_box` is the public bandwidth bounding-box update hook.
- Runtime register macros include `OPP_REG_LIST_DCN35_RI`, `VPG_DCN31_REG_LIST_RI`, `AFMT_DCN31_REG_LIST_RI`, `SE_DCN35_REG_LIST_RI`, `LE_DCN35_REG_LIST_RI`, `MCIF_WB_COMMON_REG_LIST_DCN3_5_RI`, `HWSEQ_DCN35_REG_LIST`, `OPTC_COMMON_REG_LIST_DCN3_5_RI`, and `DPP_REG_LIST_DCN35_RI`.

## Control Flow

The header has no executable runtime control flow. Its macros expand into register initializers in implementation files after `REG_STRUCT`, `SR`, `SRI_ARR`, `SRI2_ARR`, and related macros are defined.

The declared functions participate in runtime flow as follows:

- resource initialization calls `dcn35_create_resource_pool`;
- plane-state sanitation can call `dcn35_patch_unknown_plane_state`;
- clock and bandwidth update paths can call `dcn35_update_bw_bounding_box`;
- teardown code can cast the base pool through `TO_DCN35_RES_POOL`.

## Dependencies

The header includes `core_types.h` for `struct resource_pool`, `struct dc`, `struct dc_state`, and plane state types. The register-list macros depend on register names and offset macros from the DCN 3.5 register headers included by implementation files. Some macros reuse DCN20, DCN30, DCN31, and DCN32 register-list macro fragments, so consumers must include this header in a context where those fragments are also available.

## Integration Points

- `dcn35_resource.c` consumes this header for declarations, type conversion, and register-list macro expansion.
- DML and DML2 setup integrate through `dcn3_5_ip`, `dcn3_5_soc`, and `dcn35_update_bw_bounding_box`.
- Resource constructors use the register-list macros to populate OPP, VPG, AFMT, stream encoder, link encoder, MCIF writeback, HWSeq, OPTC, and DPP register structs.
- Generic display core code can treat the returned resource as `struct resource_pool *` while DCN 3.5-specific code can recover the derived type with `TO_DCN35_RES_POOL`.

## Risks

- Register-list macros are sensitive to register naming, block instance numbering, and base-index macros. A mismatch can cause compile errors or incorrect MMIO addresses.
- The macros include duplicate-looking register entries in the stream encoder list, such as repeated metadata and DIG control registers. Changes should verify whether duplicates are intentional for struct layout compatibility.
- The header mixes DCN 3.5-specific macros with reused DCN31/DCN32 fragments. Consumers must maintain include ordering so reused macro fragments are defined.
- The cast macro assumes `base` remains the first embedded resource-pool member of `struct dcn35_resource_pool`.
- Extern DML symbols must be provided elsewhere in the build.

## Test/Build Signals

- Compile-time validation should catch missing register names, missing reused macro fragments, unresolved DML externs, and mismatched function declarations.
- Runtime confidence comes from successful DCN 3.5 resource-pool construction and correct register programming by the block constructors that consume these macros.
- Functional validation should include OPP, stream encoder, link encoder, HWSeq, OPTC, DPP, and writeback paths because these are the hardware blocks most directly described by this header.
