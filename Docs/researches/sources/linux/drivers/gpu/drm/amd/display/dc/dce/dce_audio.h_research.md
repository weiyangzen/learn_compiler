# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h

## Purpose
Declares the DCE audio hardware wrapper, register lists, mask/shift tables, and public constructors/functions used by DCE resource code to instantiate and operate Azalia/DTO audio blocks.

## Important APIs/data structures
- `struct dce_audio_registers` lists endpoint, function-parameter, and DCCG audio DTO registers.
- `struct dce_audio_shift` and `struct dce_audio_mask` carry generated field metadata consumed by `reg_helper.h`.
- `struct dce_audio` embeds `struct audio base` and stores the register metadata pointers.
- `dce_audio_create()`, `dce_aud_destroy()`, `dce_aud_hw_init()`, `dce_aud_az_enable()`, `dce_aud_az_disable()`, `dce_aud_az_disable_hbr_audio()`, `dce_aud_az_configure()`, and `dce_aud_wall_dto_setup()` are the external DCE audio entry points.

## Control flow
This header has no executable control flow. Its macros expand ASIC-specific register and field lists at resource-definition time, while the function prototypes expose the implementation in `dce_audio.c` to resource construction and audio pipeline code.

## Dependencies
Includes `audio.h` for `struct audio`, signal types, and audio descriptor structures. Register-list macros depend on generated register helper macros such as `SR`, `SRI`, and field suffix definitions supplied by ASIC-specific files. The SI-only mask list is guarded by `CONFIG_DRM_AMD_DC_SI`.

## Integration points
Resource pool files use the register-list macros to create static register tables and pass them to `dce_audio_create()`. The resulting `struct audio` is consumed through the generic audio function table, keeping most callers independent of DCE register layout.

## Risks
Field-type mismatches are possible: most shifts are `uint8_t`, but several DTO fields in `struct dce_audio_shift` are `uint32_t`. Missing masks for optional fields are handled by implementation checks, so adding ASICs requires accurate zero/nonzero mask semantics. Register-list macro drift can silently misprogram audio if generated register names change.

## Test/build signals
Header health is primarily compile-time: every ASIC resource file that expands `AUD_COMMON_REG_LIST`, `AUD_COMMON_MASK_SH_LIST`, or `AUD_DCE60_MASK_SH_LIST` must compile with matching generated register headers. Runtime confirmation comes through successful creation and use of DCE audio objects.
