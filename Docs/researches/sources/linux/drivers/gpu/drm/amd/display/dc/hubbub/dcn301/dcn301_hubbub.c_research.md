# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.c

## Purpose
This implementation constructs the DCN 3.01 Hubbub object and binds it to a DCN3-oriented `hubbub_funcs` table. It mainly reuses DCN2.0/DCN2.1/DCN3 helpers while selecting DCN301 register tables and sizing defaults.

## Important APIs/Data Structures
- `hubbub301_funcs` maps the generic Hubbub interface to existing helpers: DCHUB update from DCN2, DCHUB system context from DCN2.1, VM context from DCN2, DCN3 DCC swizzle/compression, DCN3 watermark and pstate controls, DCN2 state readout, and DCN1 self-refresh helpers.
- `hubbub301_construct(...)` initializes `struct dcn20_hubbub` fields: base context, function table, register table, shift table, mask table, debug pstate index, and detile buffer size.
- `debug_test_index_pstate` is set to `0xB`.
- `detile_buf_size` is set to `184 * 1024`, labeled as 184 KB for DCN3.

## Control Flow
`hubbub301_construct` is called by resource construction code with prebuilt register, shift, and mask tables. It stores those pointers and assigns the DCN301 function table. After construction, all runtime operations dispatch through `hubbub3->base.funcs`.

## Dependencies
- Includes `dm_services.h`, `dcn301_hubbub.h`, and `reg_helper.h`.
- Uses externally implemented helpers declared in DCN2/DCN2.1/DCN3 headers, including `hubbub2_update_dchub`, `hubbub21_init_dchub`, `hubbub2_init_vm_ctx`, `hubbub3_program_watermarks`, and `hubbub3_force_pstate_change_control`.
- Uses register-helper context macros `REG`, `CTX`, `DC_LOGGER`, and `FN`, although this file does not perform direct register programming.

## Integration Points
- The constructor is the entry point for instantiating DCN301 Hubbub resources.
- `hubbub301_funcs` integrates DCN301 with the common display core through `struct hubbub_funcs`.
- The function table relies on DCN301 header macros to ensure the supplied register tables contain both DCN30 and HVM fields.

## Risks
- Since most behavior is inherited, a mismatch between `hubbub301_funcs` and the DCN301 register list can surface only at runtime when a callback accesses unavailable fields.
- The duplicated macro definitions for `REG`, `CTX`, and `FN` are benign but make local edits easier to misread.
- Hard-coded detile buffer sizing must match hardware expectations for DCC capability calculations.

## Test/Build Signals
- Build failures would indicate missing helper declarations or incompatible `struct hubbub_funcs` members.
- Runtime validation should focus on DCC capability, watermarks, VM initialization, and pstate/self-refresh behavior on DCN301 hardware paths.
