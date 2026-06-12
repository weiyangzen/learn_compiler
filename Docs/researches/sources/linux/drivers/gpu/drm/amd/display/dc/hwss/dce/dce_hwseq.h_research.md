# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce/dce_hwseq.h

## Purpose
This header is the common DCE/DCN hardware sequencer register and field catalog. It defines generation-specific register-list macros, mask/shift-list macros, shift/mask struct layouts, blender mode enum values, and public DCE HWSEQ helper prototypes.

## Important APIs/Data Structures
Register-list macros cover DCEF, blender, pixel-rate, PHY PLL, DCE6/8/10/11/112/120, VG20, and DCN1/DCN2/DCN21/DCN201/DCN30/DCN301/DCN302/DCN303 variants. Mask-list macros mirror those families. `struct dce_hwseq_registers` stores indexed register addresses for clocks, blender locks/control, pixel-rate controls, memory power, DCHUB/MMHUB, domain power gating, VGA, and DCN global registers. `struct dce_hwseq_shift` and `struct dce_hwseq_mask` are generated from `HWSEQ_REG_FIELD_LIST` and DCN extensions. `enum blnd_mode` defines current-pipe, other-pipe, and blending modes.

## Control Flow
The header has no executable control flow. It drives compile-time construction of register tables and field accessors used by DCE/DCN HWSEQ implementation files.

## Dependencies
It includes `dc_types.h` and relies heavily on generated register macros such as `SR`, `SRII`, `MMHUB_SR`, `HWS_SF`, and hardware-specific `mm*` names supplied by ASIC register headers. It conditionally exposes DCE6 support when `CONFIG_DRM_AMD_DC_SI` is defined.

## Integration Points
ASIC-specific resource files use these macros to initialize `dce_hwseq_registers`, shifts, and masks. `dce_hwseq.c` uses the structs and prototypes to implement common sequencing helpers. Later DCN HWSS files inherit or extend the DCN field-list macros for generation-specific initialization and power sequencing.

## Risks
The file is large and macro-heavy, so register-list or field-list drift can break unrelated generations. Indexed arrays assume fixed instance counts and must match hardware capability. Conditional register presence is sometimes handled by zero checks in C code, so incorrect register defaults can become runtime no-ops instead of compile errors.

## Test/Build Signals
Build coverage across multiple ASIC generations is the main signal. Useful configurations include SI-enabled DCE6, DCE-only, and FP-enabled DCN builds. Runtime validation should cover pixel-rate source switching, blender update locks, memory power controls, and DCN global register access on each supported generation.
