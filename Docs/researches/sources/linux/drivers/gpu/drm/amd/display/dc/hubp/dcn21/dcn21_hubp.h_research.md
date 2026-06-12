# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.h

## Purpose

This header defines the DCN21 HUBP register-list additions, field-list additions, object layout, constructor, and DCN21-specific helper prototypes. It layers DCN21 host-VM deadline and request-size support on top of the DCN20 and DCN10 HUBP definitions.

## Important APIs and Data Structures

- `TO_DCN21_HUBP()` casts a generic `struct hubp *` to `struct dcn21_hubp *`.
- `HUBP_REG_LIST_DCN21` expands the DCN2 common register list and adds `FLIP_PARAMETERS_3` through `FLIP_PARAMETERS_6` and `VBLANK_PARAMETERS_5` through `VBLANK_PARAMETERS_6`.
- `HUBP_MASK_SH_LIST_DCN21_COMMON` adds DCN21 fields for VM group/VM request deadline timing, chroma flip timing, and `VM_GROUP_SIZE`.
- `HUBP_MASK_SH_LIST_DCN21` adds `RB_ALIGNED` to the common DCN21 field list.
- `struct dcn21_hubp` embeds `struct hubp`, `struct dcn_hubp_state`, DCN2 register/shift/mask table pointers, and a platform workaround offset field.
- `hubp21_construct()`, `apply_DEDCN21_142_wa_for_hostvm_deadline()`, `hubp21_program_deadline()`, and `hubp21_program_requestor()` are declared for use by resource code and later generations.

## Control Flow

The header itself is compile-time scaffolding. Generated DCN21 register table code expands the macros, then calls `hubp21_construct()`. The exported deadline and requestor helpers are also reused by DCN30 code, so DCN21 timing behavior becomes a base for later generations.

## Dependencies

The header includes `../dcn20/dcn20_hubp.h` and `../dcn10/dcn10_hubp.h`. It depends on DCN2 register structures, common DCN field macros, generated register macros, generic `struct hubp`, `struct dc_context`, and DML register structs.

## Integration Points

This header connects DCN21 ASIC register definitions to the implementation in `dcn21_hubp.c` and provides reusable helpers for DCN30. The generic display core sees DCN21 through `struct hubp`, while DCN21-specific timing workarounds and VM group fields are exposed through the declared functions.

## Risks

- The field list duplicates much of DCN2 shared common content rather than directly reusing `HUBP_MASK_SH_LIST_DCN2_SHARE_COMMON`; macro drift between DCN20 and DCN21 can introduce subtle differences.
- `struct dcn21_hubp` stores pointers to `struct dcn_hubp2_*`, so the broad DCN2+ table must contain DCN21 additions.
- The `PLAT_54186_wa_chroma_addr_offset` member is declared here but not actively used in the listed implementation, which may confuse future maintenance.
- DCN30 reuse of `hubp21_program_requestor()` means changing DCN21 requestor semantics can affect DCN30.

## Test and Build Signals

Build coverage should ensure generated DCN21 tables include the six added timing registers and all fields used by the DCN21 implementation. Runtime tests should verify host-VM deadline fields, VM group request-size programming, constructor wiring, and DCN30 reuse of DCN21 helpers. DML validation logs are a useful signal for field mapping correctness.
