# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.h

## Purpose
`renoir_ppt.h` is the public header for Renoir's SMU12 PPT implementation. It declares the callback installer and defines fixed UMD pstate frequencies used by Renoir performance-profile code.

## Important APIs/Data Structures
- `renoir_set_ppt_funcs(struct smu_context *smu)` installs Renoir PPT callbacks and maps into an SMU context.
- `RENOIR_UMD_PSTATE_GFXCLK`, `RENOIR_UMD_PSTATE_SOCCLK`, and `RENOIR_UMD_PSTATE_FCLK` provide MHz constants for profile clock programming.
- `RENOIR_UMD_PSTATE_VCNCLK` packs VCN clock information for hard-min and soft-max VCN firmware messages.

## Control Flow
The header has no runtime control flow. Its constants are consumed by `renoir_ppt.c` when constructing standard/profile performance levels and clock-level output.

## Dependencies
The installer declaration depends on `struct smu_context` from surrounding SMU headers. The constants depend on the Renoir SMU firmware contract for UMD pstate message parameters.

## Integration Points
Platform selection code calls `renoir_set_ppt_funcs` when a Renoir SMU12 device is selected. Renoir profile programming and sysfs clock emission use the constants to present or force standard UMD clock states.

## Risks
- Incorrect constants would alter forced profile behavior and user-visible clock levels.
- The VCN clock value is a packed firmware parameter, so treating it as a plain MHz value would be incorrect.
- Include-order issues can occur if this header is included without a visible `struct smu_context` declaration.

## Test/Build Signals
The primary signal is successful compilation of code that includes the header and calls `renoir_set_ppt_funcs`. Runtime validation is indirect through Renoir performance profile transitions and clock-level sysfs output matching the expected fixed UMD values.
