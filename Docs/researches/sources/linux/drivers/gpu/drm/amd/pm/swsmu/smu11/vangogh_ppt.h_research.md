# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.h

## Purpose
`vangogh_ppt.h` is the public header for the VanGogh SMU PPT implementation. It declares the PPT function installer and defines fixed UMD pstate frequencies plus RLC power-status constants used by `vangogh_ppt.c`.

## Important APIs/Data Structures
- `vangogh_set_ppt_funcs(struct smu_context *smu)` is the exported setup function that assigns VanGogh `pptable_funcs` and mapping tables to an SMU context.
- `VANGOGH_UMD_PSTATE_*` macros define standard, peak, min-SCLK, and min-MCLK profile frequencies for GFXCLK, SOCCLK, FCLK, VCLK, and DCLK in MHz.
- `RLC_STATUS_OFF` and `RLC_STATUS_NORMAL` define RLC power notification states.

## Control Flow
This header has no runtime control flow. It is included by the VanGogh implementation and any selector code that needs to install VanGogh PPT callbacks. The constants feed performance profile selection, clock-level presentation, and RLC notification message parameters in the implementation file.

## Dependencies
The declaration depends on `struct smu_context` being visible to including code, normally through broader SMU headers included before or alongside this header. The frequency constants depend on matching expectations in VanGogh PM firmware.

## Integration Points
The main integration point is platform selection code calling `vangogh_set_ppt_funcs`. The UMD pstate macros integrate with sysfs clock reporting and forced performance-level handling in `vangogh_ppt.c`. The RLC status values integrate with `SMU_MSG_RlcPowerNotify`.

## Risks
- The fixed pstate frequency values are firmware-contract constants; changing them without matching firmware expectations would alter user-visible forced profile behavior.
- The header only declares the installer, so mismatched prototypes between this file and the implementation would break compilation.
- Because this file does not include the SMU context definition directly, include-order assumptions matter.

## Test/Build Signals
Build success of files including this header is the primary signal. Runtime validation comes indirectly from VanGogh profile transitions, clock-level sysfs output showing the expected UMD values, and successful RLC power notifications using the defined status constants.
