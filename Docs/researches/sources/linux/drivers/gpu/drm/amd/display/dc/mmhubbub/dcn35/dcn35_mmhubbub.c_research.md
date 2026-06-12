# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.c

## Purpose
Provides DCN3.5 MMHUBBUB construction and fine-grain clock-gating control while reusing the DCN3.2 MMHUBBUB implementation.

## Important APIs/Data Structures
- `dcn35_mmhubbub_construct()` casts DCN35 register/shift/mask tables to DCN30-compatible types and delegates to `dcn32_mmhubbub_construct()`.
- `dcn35_mmhubbub_set_fgcg()` toggles `MMHUBBUB_FGCG_REP_DIS`.

## Control Flow
Construction is a thin wrapper over DCN32 construction. FGCg control writes the inverse of `enabled` to the disable bit, so `enabled == true` clears `MMHUBBUB_FGCG_REP_DIS`.

## Dependencies
- Includes `dcn35_mmhubbub.h` and `reg_helper.h`.
- Reuses DCN32/DCN30 MMHUBBUB object layout and function table setup.

## Integration Points
- Called by DCN3.5 resource initialization to create MCIF writeback blocks.
- Exposes clock-gating control for power-management or initialization code.

## Risks
- Constructor casts rely on DCN35 tables being layout-compatible with the DCN30/DCN32 base lists plus appended fields.
- Inverted enable semantics for the disable bit can be misread by callers or future maintainers.

## Test/Build Signals
- Build coverage validates register-field availability for `MMHUBBUB_CLOCK_CNTL`.
- Runtime validation is clock-gating behavior and unchanged MCIF writeback operation after delegation to DCN32 logic.
