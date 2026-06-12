# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.c

## Purpose
Implements DCN4.2 MMHUBBUB fine-grain clock-gating control.

## Important APIs/Data Structures
- `dcn42_mmhubbub_set_fgcg()` writes `MMHUBBUB_CLOCK_CNTL.MMHUBBUB_FGCG_REP_DIS`.
- Uses `struct dcn30_mmhubbub` storage with DCN35 register/shift/mask casts.

## Control Flow
The function writes the inverse of the requested `enabled` state to the hardware disable bit. There is no constructor in this file; it provides only the FGCg control hook.

## Dependencies
- Includes `dcn35/dcn35_mmhubbub.h`, `dcn42_mmhubbub.h`, and `reg_helper.h`.
- Reuses DCN35 MMHUBBUB register field definitions for clock control.

## Integration Points
- Used by DCN4.2 display initialization or power-management code that needs to toggle MMHUBBUB FGCg.
- Complements the DCN42 Makefile object inclusion.

## Risks
- DCN42 relies on DCN35 clock-control structure compatibility.
- Since this file only supplies FGCg control, construction and common MCIF behavior must be provided elsewhere through inherited code paths.

## Test/Build Signals
- Build validates the DCN35 field definitions are visible to DCN42.
- Runtime validation is limited to clock-gating behavior and no regressions in writeback when FGCg is toggled.
