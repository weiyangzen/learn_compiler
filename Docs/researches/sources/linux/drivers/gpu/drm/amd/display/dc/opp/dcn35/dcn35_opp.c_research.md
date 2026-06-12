# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.c

## Purpose
This source provides the small DCN3.5 OPP specialization over DCN2.0. It reuses DCN20 construction and behavior, adds fine-grain clock gating control through `OPP_TOP_CLK_CONTROL`, and extends register-state readback with ABM control.

## Important APIs/Data Structures
- `dcn35_opp_construct()` casts DCN35 register metadata to DCN20-compatible metadata and delegates to `dcn20_opp_construct()`.
- `dcn35_opp_set_fgcg()` writes `OPP_FGCG_REP_DIS` to enable or disable fine-grain clock gating behavior.
- `dcn35_opp_read_reg_state()` reads DPG, FMT, ABM, pipe, CRC, OPPBUF, and DSCRM state into `struct dcn_opp_reg_state`.
- The file uses `struct dcn20_opp` as the runtime object while interpreting register/shift/mask pointers as DCN35 structures.

## Control Flow
Construction is a compatibility wrapper: the DCN35 object gets the DCN20 vtable unless a caller separately wires DCN35-specific function pointers. Fine-grain clock gating is a direct register update with inverted boolean semantics: `enable` writes `!enable` to the disable field. Register readback directly samples the expanded DCN35 register set.

## Dependencies
The file includes `dcn35_opp.h` and `reg_helper.h`, and depends on DCN20 OPP object layout compatibility. It relies on generated DCN35 register fields `OPP_TOP_CLK_CONTROL`, `OPP_FGCG_REP_DIS`, and `OPP_ABM_CONTROL`.

## Integration Points
DCN35 resource code should call `dcn35_opp_construct()` for OPP creation and use `dcn35_opp_set_fgcg()` during clock-gating or power-management setup. Debug/state collection can use `dcn35_opp_read_reg_state()` to include ABM state absent from DCN20 readback.

## Risks
The constructor delegates to DCN20 and therefore does not install a DCN35-specific vtable by itself; any expectation that `dcn35_opp_read_reg_state()` replaces the DCN20 readback must be wired elsewhere. The FGCg API writes inverted logic, which is easy to misuse. Casting DCN35 register metadata to DCN20 metadata assumes base layout compatibility.

## Test/Build Signals
Build signals include successful compilation against DCN35 generated registers. Runtime signals include correct OPP behavior inherited from DCN20, no regressions when FGCg is toggled, and register-state dumps showing valid `opp_abm_control`.
