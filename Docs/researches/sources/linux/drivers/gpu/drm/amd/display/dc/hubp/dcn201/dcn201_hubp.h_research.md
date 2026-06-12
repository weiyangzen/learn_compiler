# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.h

## Purpose

This header defines the DCN201 HUBP register table, mask/shift table, object layout, and constructor prototype. It represents DCN201 as a hybrid between DCN10 common registers and selected DCN20 features.

## Important APIs and Data Structures

- `TO_DCN201_HUBP()` casts a generic `struct hubp *` to `struct dcn201_hubp *`.
- `HUBP_REG_LIST_DCN201` combines the base `HUBP_REG_LIST_DCN` with DCN2-style `PREFETCH_SETTINGS`, `DCSURF_FLIP_CONTROL2`, cursor0 registers, DMDATA registers, and a limited flip-parameter set.
- `HUBP_MASK_SH_LIST_DCN201` combines DCN common fields with DCN201-supported prefetch, triple-buffer, cursor, DMDATA, flip, vready, and update-lock fields.
- `DCN201_HUBP_REG_VARIABLE_LIST` aliases `DCN2_HUBP_REG_COMMON_VARIABLE_LIST`.
- `DCN201_HUBP_REG_FIELD_VARIABLE_LIST` aliases `DCN2_HUBP_REG_FIELD_VARIABLE_LIST`.
- `struct dcn201_hubp_registers`, `struct dcn201_hubp_shift`, and `struct dcn201_hubp_mask` are the generated register and field table containers.
- `struct dcn201_hubp` embeds `struct hubp`, `struct dcn_hubp_state`, and DCN201 table pointers.
- `dcn201_hubp_construct()` is the exported constructor.

## Control Flow

The header participates in compile-time register-table construction. Resource code expands `HUBP_REG_LIST_DCN201` and `HUBP_MASK_SH_LIST_DCN201`, instantiates the table structs, then calls `dcn201_hubp_construct()` so the C implementation can attach the DCN201 vtable.

## Dependencies

The header includes both `../dcn10/dcn10_hubp.h` and `../dcn20/dcn20_hubp.h`, reflecting its hybrid nature. It depends on common register-list macros, DCN2 field-list macros, generated register macros, and generic HUBP/display core type definitions.

## Integration Points

This header is the compile-time contract between DCN201 ASIC resource definitions and `dcn201_hubp.c`. It also exposes DCN201 to generic display core code through a normal `struct hubp` base object, while letting the implementation reuse DCN10 and DCN20 helper APIs.

## Risks

- The register list omits VM aperture/context registers from `HUBP_REG_LIST_DCN_VM`, while the aliased DCN2 variable list contains fields for broader DCN2 behavior; table users must know which registers are actually initialized.
- The mask list does not include every DCN2 shared field, so inherited helper calls must only touch supported fields.
- The closing include-guard comment references DCN20, which is cosmetic but can confuse maintainers.
- Because the data structures alias DCN2 common lists, accidental use of a full DCN20 helper could access unsupported DCN201 registers.

## Test and Build Signals

Build coverage should ensure all fields touched by `dcn201_hubp.c` are present in the generated tables. Runtime checks should cover DCN201 construction, requestor setup, DMDATA, triple-buffer fields, cursor registers, and readback through reused DCN2 state functions. Register access tracing is useful to confirm unsupported VM/PTE fields are not programmed on DCN201.
