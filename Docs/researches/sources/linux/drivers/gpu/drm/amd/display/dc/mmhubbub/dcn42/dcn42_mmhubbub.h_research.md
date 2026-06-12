# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.h

## Purpose
Declares the DCN4.2 MMHUBBUB fine-grain clock-gating helper.

## Important APIs/Data Structures
- `dcn42_mmhubbub_set_fgcg(struct dcn30_mmhubbub *mcif_wb30, bool enabled)` toggles MMHUBBUB FGCg.

## Control Flow
No executable logic is present. The header exposes a single generation-specific power/clock-control function.

## Dependencies
- Includes `mcif_wb.h`, `dcn32/dcn32_mmhubbub.h`, and `dcn35/dcn35_mmhubbub.h`.
- Uses the `dcn30_mmhubbub` base type inherited through DCN32/DCN35 definitions.

## Integration Points
- Included by DCN42 resource or power-management code that needs MMHUBBUB clock-gating control.
- Reuses inherited MMHUBBUB definitions rather than defining new DCN42 structures.

## Risks
- The dependency on DCN35 definitions assumes DCN42 uses compatible clock-control fields.
- The API does not expose constructor behavior, so initialization must be paired correctly outside this header.

## Test/Build Signals
- Compile-time signal is successful inclusion with inherited MMHUBBUB types.
- Runtime signal is correct FGCg programming on DCN4.2 hardware.
