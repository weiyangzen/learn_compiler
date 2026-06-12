# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h

## Purpose

This header defines the DCN2.0 MPC register contract and public entry points used by AMD Display Core to control MPCC blending, output CSC/denorm, OGAM output gamma, memory power, and idle assertions. It extends the DCN1.0 MPC register model with DCN2-specific MPCC gain fields, OGAM LUT/register-bank programming fields, OCSC debug/status fields, and MPC output denormalization controls.

## Important APIs/Data Structures

- `TO_DCN20_MPC()` casts the generic `struct mpc` base object to `struct dcn20_mpc`.
- `MPC_REG_LIST_DCN2_0`, `MPC_OUT_MUX_REG_LIST_DCN2_0`, and `MPC_DBG_REG_LIST_DCN2_0` enumerate per-MPCC, per-OPP, and debug registers used by generated ASIC register tables.
- `MPC_REG_VARIABLE_LIST_DCN2_0` expands into `struct dcn20_mpc_registers`, including arrays indexed by `MAX_MPCC` and `MAX_OPP`.
- `MPC_COMMON_MASK_SH_LIST_DCN2_0` and `MPC_REG_FIELD_LIST_DCN2_0` define register field shift/mask members for blending, OGAM, OCSC, denorm, and power fields.
- `struct dcn20_mpc` embeds `struct mpc base` and stores `mpcc_in_use_mask`, `num_mpcc`, and pointers to register, shift, and mask tables.
- Public functions include `dcn20_mpc_construct`, `mpc2_update_blending`, `mpc2_set_denorm`, `mpc2_set_denorm_clamp`, `mpc2_set_output_csc`, `mpc2_set_ocsc_default`, `mpc2_set_output_gamma`, `mpc2_assert_idle_mpcc`, `mpc2_assert_mpcc_idle_before_connect`, and `mpc20_power_on_ogam_lut`.

## Control Flow

The header itself contains no executable flow, but it establishes the flow used by the DCN2 implementation: construct a `dcn20_mpc`, bind it to register metadata, initialize MPCC state through the common MPC interface, then invoke function-table operations to program blending, output color conversion, denorm, and OGAM. OGAM programming is represented as banked RAM A/RAM B register groups with LUT index/control/data registers and region start/end/slope fields. OCSC debug status uses `MPC_OCSC_TEST_DEBUG_DATA_STATUS_IDX` and the associated debug field mask to retrieve current OCSC mode.

## Dependencies

This file depends directly on `dcn10/dcn10_mpc.h` for common MPC register lists, field lists, base structures, and helper constants such as `MAX_MPCC` and `MAX_OPP`. Its declarations also depend on shared Display Core types such as `struct dc_context`, `struct mpc`, `struct mpcc_blnd_cfg`, `enum dc_color_depth`, `struct mpc_denorm_clamp`, `enum mpc_output_csc_mode`, `enum dc_color_space`, and `struct pwl_params`.

## Integration Points

ASIC-specific resource code is expected to instantiate register tables with the macros from this header and pass them to `dcn20_mpc_construct`. The resulting object participates in the generic MPC function-table interface through the embedded `struct mpc base`. Later generations include this header and reuse or extend its register fields, especially DCN3 headers that build on `MPC_REG_VARIABLE_LIST_DCN2_0` and `MPC_REG_FIELD_LIST_DCN2_0`.

## Risks

Register list and field-list macros must remain synchronized with the generated register headers and implementation code; missing fields will usually fail at compile time, but wrong masks/shifts can silently program hardware incorrectly. Many arrays are indexed by MPCC or OPP IDs, so callers must respect hardware bounds. OGAM bank/control definitions are hardware-specific, and mixing DCN2 field definitions with a different generation can corrupt color-management programming.

## Test/Build Signals

The primary signal is a kernel/driver build for AMD Display Core configurations that include DCN2 MPC code. Compile failures in ASIC register-table initializers, `struct dcn20_mpc_*` initializers, or implementations of the declared `mpc2_*` APIs indicate macro or declaration drift. Runtime validation is hardware-facing: display bring-up, blending, output color conversion, gamma programming, and MPCC idle assertions on DCN2-class hardware.
