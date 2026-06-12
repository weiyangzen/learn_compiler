# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.h

## Purpose
This header defines the DCN2 display writeback controller register map, masks, wrapper type, constructor, and externally shared DWB helper prototypes.

## Important APIs/Data Structures
Key macros are `TO_DCN20_DWBC`, `DWBC_COMMON_REG_LIST_DCN2_0`, `DWBC_COMMON_MASK_SH_LIST_DCN2_0`, and `DWBC_REG_FIELD_LIST_DCN2_0`. Structures include `dcn20_dwbc_registers`, `dcn20_dwbc_mask`, `dcn20_dwbc_shift`, and `dcn20_dwbc`. Declared functions include `dcn20_dwbc_construct()`, `dwb2_disable()`, `dwb2_is_enabled()`, `dwb2_set_stereo()`, `dwb2_set_new_content()`, `dwb2_config_dwb_cnv()`, `dwb2_set_scaler()`, `dwb_program_vert_scalar()`, and `dwb_program_horz_scalar()`.

## Control Flow
No executable flow is present. Macro lists are expanded by resource code to populate per-instance register descriptor tables; implementation files use those descriptors through register helper macros.

## Dependencies
The header depends on generic `struct dwbc`, writeback parameter structs, scaling taps, and ASIC register symbols available where tables are instantiated.

## Integration Points
`dcn20_dwb.c` consumes CNV/WBSCL register descriptors. `dcn20_dwb_scl.c` consumes the WBSCL coefficient and filter fields. Resource construction uses the constructor and the macro lists together.

## Risks
This header is broad and tightly coupled to hardware register naming. Missing a field in any generation-specific table causes compile-time failures; wrong masks can cause runtime corruption of adjacent bits.

## Test/Build Signals
Successful compilation of both DWB implementation files validates the macro field surface. Runtime tests should exercise converter setup, scaling, stereo, new-content, warmup, and enable-state reads.
