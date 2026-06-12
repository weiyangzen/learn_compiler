# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h

## Purpose
This header defines the DCN 3.0 HUBP register and bit-field surface and declares the DCN3 HUBP programming entry points. It is the generation bridge from DCN2.x HUBP support into DCN3 behavior, especially DMData VM control, alpha-plane enablement, flip/vblank timing fields, request sizing, cursor fields, VM aperture fields, and current read-line/status access.

## Important APIs/Data Structures
The main exported macros are `HUBP_REG_LIST_DCN30`, `HUBP_MASK_SH_LIST_DCN30_BASE`, and `HUBP_MASK_SH_LIST_DCN30`. They expand lower-generation lists from `dcn20_hubp.h` and `dcn21_hubp.h` and add DCN3-specific fields such as `DCN_DMDATA_VM_CNTL`, `ALPHA_PLANE_EN`, `NUM_PKRS`, VM flip/vblank timing, `VMID`, and `PIPE_READ_LINE`. The declared APIs include construction, VM aperture setup, flip/address programming, surface configuration, tiling, DCC, DMData, state reads, initialization, tiling clear, current-read-line query, and underflow-status query.

## Control Flow
This file has no executable control flow. It shapes control flow indirectly: ASIC resource code instantiates a DCN3 HUBP by supplying the register arrays and shift/mask structs to `hubp3_construct`, then calls the declared operations through the common `struct hubp_funcs` interface implemented elsewhere.

## Dependencies
It includes `dcn20/dcn20_hubp.h` and `dcn21/dcn21_hubp.h`, so its macro lists depend on the lower-generation register definitions and helper macros such as `HUBP_SF`, `SRI`, and `HUBP_MASK_SH_LIST_DCN_VM`. The prototypes depend on common DC display types: `struct hubp`, `struct dcn20_hubp`, `struct dc_context`, `struct dc_plane_address`, `struct dc_tiling_info`, `struct plane_size`, DLG/TTU/RQ register structs, and DCC/DMData structs.

## Integration Points
The macro lists are consumed by ASIC-specific register tables to generate register offsets and field masks. The function declarations are consumed by later generation files, notably DCN31/DCN32/DCN35/DCN42, which reuse `hubp3_*` implementations in their own function tables.

## Risks
The macro is long and order-sensitive: missing a field in the shift/mask list can compile but cause incorrect register updates at runtime. Fields shared with later generations must match actual register specs; over-including unsupported fields risks invalid accesses when a register table omits a register.

## Test/Build Signals
Primary build signal is successful compilation of AMD DC display code with generated register tables using these macros. Runtime signals are correct plane flips, cursor behavior, VM fault/underflow handling, DMData completion, and no HUBP underflow or register-access faults on DCN3-class hardware.
