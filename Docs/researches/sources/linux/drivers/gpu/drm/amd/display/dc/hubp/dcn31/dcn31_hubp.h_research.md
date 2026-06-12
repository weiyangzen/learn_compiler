# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.h

## Purpose
This header defines the DCN 3.1 HUBP field mask list and declares the DCN31-specific public HUBP functions. It extends the DCN30 surface with fields needed for unbounded requesting, soft reset, cursor request mode, flip/vblank VM request timing, read-line reporting, and segment allocation error status.

## Important APIs/Data Structures
The key macro is `HUBP_MASK_SH_LIST_DCN31(mask_sh)`. It expands a complete register-field list rather than simply wrapping DCN30, adding fields such as `HUBP_UNBOUNDED_REQ_MODE`, `HUBP_SOFT_RESET`, `CURSOR_REQ_MODE`, `REFCYC_PER_VM_REQ_FLIP`, `REFCYC_PER_VM_REQ_VBLANK`, and `HUBP_SEG_ALLOC_ERR_STATUS`. Declared APIs are `hubp31_construct`, `hubp31_soft_reset`, `hubp31_set_unbounded_requesting`, `hubp31_program_extended_blank_value`, and `hubp31_get_det_config_error`.

## Control Flow
The header has no executable logic. It defines the available field surface used by register table construction and provides prototypes for the implementation file and later generations.

## Dependencies
It includes DCN20, DCN21, and DCN30 HUBP headers. The macro body depends on generated register naming conventions for `HUBP0`, `HUBPREQ0`, `HUBPRET0`, and `CURSOR0_0` register blocks, plus the `HUBP_SF` and VM mask-list helper macros.

## Integration Points
ASIC-specific DCN31 register/mask definitions consume `HUBP_MASK_SH_LIST_DCN31`. DCN32 and DCN35 include this header and reuse its prototypes for common behavior. The constructor prototype is the integration point for resource creation.

## Risks
The field list must remain synchronized with both hardware register specs and the implementation functions. Removing `CURSOR_REQ_MODE`, `HUBP_SOFT_RESET`, or `HUBP_SEG_ALLOC_ERR_STATUS` would break DCN31 operations at compile time or runtime. Long macro lists are also vulnerable to subtle copy/paste mismatches between luma/chroma and flip/vblank fields.

## Test/Build Signals
Compile coverage should instantiate DCN31 register shift/mask structs using this list. Runtime validation should include unbounded request toggling, soft reset, blank extension programming, read-line/state reporting, and DET allocation error observation on DCN31-class hardware.
