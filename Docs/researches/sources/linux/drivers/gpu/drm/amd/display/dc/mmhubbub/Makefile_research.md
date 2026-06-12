# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/Makefile

## Purpose
Adds MMHUBBUB/MCIF writeback implementation objects to the AMD display build.

## Important APIs/Data Structures
- `MMHUBBUB_DCN20`, `MMHUBBUB_DCN32`, `MMHUBBUB_DCN35`, and `MMHUBBUB_DCN42` list generation-specific object files.
- `AMD_DAL_MMHUBBUB_DCN*` variables prefix object paths with `$(AMDDALPATH)/dc/mmhubbub/...`.
- `AMD_DISPLAY_FILES` receives the selected objects.

## Control Flow
The Makefile conditionally adds DCN20, DCN32, and DCN35 MMHUBBUB objects under `CONFIG_DRM_AMD_DC_FP`. DCN42 is added outside that conditional block.

## Dependencies
- Depends on the kernel build system variables `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, and `AMD_DISPLAY_FILES`.
- References the listed generation-specific MMHUBBUB object names.

## Integration Points
- Determines which MMHUBBUB implementation files are compiled into the AMD display driver.
- The unconditional DCN42 stanza means DCN42 MMHUBBUB participates even when the earlier floating-point gated block is skipped.

## Risks
- Build gating differences between DCN42 and earlier generations can expose missing dependencies if DCN42 code requires symbols only present under `CONFIG_DRM_AMD_DC_FP`.
- Object list drift can leave new generation files unbuilt.

## Test/Build Signals
- Primary signal is successful kernel/driver build with relevant configuration.
- Missing object or path issues appear as build-system failures.
