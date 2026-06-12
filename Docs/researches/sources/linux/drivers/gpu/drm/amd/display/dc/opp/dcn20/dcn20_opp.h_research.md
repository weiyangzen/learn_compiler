# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h

## Purpose
This header defines the DCN2.0 OPP extension over DCN1.0, adding DPG registers/fields, 4:2:2 edge controls, DSCRM readback storage, and public APIs for pattern generation and DCN20 construction.

## Important APIs/Data Structures
- `TO_DCN20_OPP()` casts `struct output_pixel_processor` to `struct dcn20_opp`.
- `OPP_DPG_REG_LIST()` defines DPG control, dimensions, offset/segment, color, ramp, and status registers.
- `OPP_REG_LIST_DCN20()` extends DCN10 registers with DPG, `FMT_422_CONTROL`, and `OPPBUF_CONTROL1`.
- `OPP_REG_VARIABLE_LIST_DCN2_0` adds DPG fields and `DSCRM_DSC_FORWARD_CONFIG`.
- `OPP_DPG_MASK_SH_LIST()` and `OPP_MASK_SH_LIST_DCN20()` enumerate DPG controls, DPG dimensions/colors/ramp/status, and `FMT_LEFT_EDGE_EXTRA_PIXEL_COUNT`.
- `struct dcn20_opp_registers`, `struct dcn20_opp_shift`, `struct dcn20_opp_mask`, and `struct dcn20_opp` define the object and register metadata.
- Declared APIs cover DPG setup, blank-color setup, DPG status, left-edge pixel handling, register readback, and construction.

## Control Flow
This header is consumed by generated register tables and the DCN20 implementation. DCN20 construction stores the expanded metadata and installs callbacks that use inherited DCN10 format programming plus DCN20 DPG-specific controls.

## Dependencies
It includes `dcn10/dcn10_opp.h`, so all DCN10 OPP data structures and field lists are prerequisites. It also depends on display test-pattern enums, `struct tg_color`, `enum dc_pixel_encoding`, and `struct dcn_opp_reg_state` from common display headers.

## Integration Points
DCN20 and later OPP implementations include this header to inherit format-control behavior and add pattern generation. DCN35 extends the register list from this file.

## Risks
The DCN20 field list appends to DCN10 field lists; shift/mask structs must be initialized with exactly matching macro order. DPG fields are numerous and grouped by color/ramp/status, so register-table mismatches can cause pattern generator failures that are hard to diagnose.

## Test/Build Signals
Compilation validates generated register-field availability. Functional signals include DP test pattern generation, DPG blank/pending behavior, left-edge chroma handling in 4:2:2/4:2:0 modes, and successful register-state dumping including `DSCRM_DSC_FORWARD_CONFIG`.
