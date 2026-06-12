# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.h

## Purpose
This header declares the DCN3.5 OPP register extension and APIs. It builds on DCN20 OPP by adding top-level clock-control and ABM registers plus a fine-grain clock-gating field.

## Important APIs/Data Structures
- `OPP_REG_VARIABLE_LIST_DCN3_5` extends DCN2.0 register variables with `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`.
- `OPP_MASK_SH_LIST_DCN35()` extends DCN20 masks with `OPP_FGCG_REP_DIS`.
- `OPP_DCN35_REG_FIELD_LIST(type)` wraps the DCN20 field list and adds `OPP_FGCG_REP_DIS`.
- `struct dcn35_opp_registers`, `struct dcn35_opp_shift`, and `struct dcn35_opp_mask` define DCN35 metadata tables.
- Declared functions are `dcn35_opp_construct()`, `dcn35_opp_set_fgcg()`, and `dcn35_opp_read_reg_state()`.

## Control Flow
The header supports a construction flow where DCN35 metadata is passed to a DCN20-compatible OPP object. The implementation then uses DCN35 casts only for the added fields when programming fine-grain clock gating or reading ABM state.

## Dependencies
It includes `dcn20/dcn20_opp.h`, inheriting all DCN20 OPP types, DPG fields, and constructor behavior. Generated register headers must provide `OPP_TOP_CLK_CONTROL`, `OPP_ABM_CONTROL`, and `OPP_FGCG_REP_DIS` definitions.

## Integration Points
DCN35 resource code includes this header to construct OPPs and configure OPP clock gating. It also provides a register-state readback hook for debug flows that need DCN35 ABM visibility.

## Risks
The field-list macro uses an anonymous struct wrapper, so initializer style must match this shape. The public constructor takes a `struct dcn20_opp *`, reinforcing that DCN35 relies on DCN20 object layout rather than a distinct `struct dcn35_opp`.

## Test/Build Signals
Compilation validates register and field macro compatibility. Runtime validation should include OPP FGCg enable/disable paths, ABM-related state readback, and inherited DPG/format behavior from DCN20.
