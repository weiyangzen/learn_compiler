# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_stream_encoder.h

## Purpose
- Defines the DCE stream encoder private type, register lists, field shift/mask structures, and constructor/API declarations used by the DCE110 stream encoder implementation.
- Provides ASIC-family macro variants for common DCE, DCE80/100/110/112/120, SOC, and DCN stream encoder register and field layouts.

## Important APIs/Data Structures
- `DCE110STRENC_FROM_STRENC()` converts a generic `struct stream_encoder` pointer into `struct dce110_stream_encoder`.
- `struct dce110_stream_enc_registers` stores resolved register addresses for AFMT, HDMI, DP, DIG, TMDS, DAC source selection, MSA, and data-buffer controls.
- `struct dce_stream_encoder_shift` and `struct dce_stream_encoder_mask` contain field shifts and masks used by register helper macros in the C implementation.
- `struct dce110_stream_encoder` embeds the generic `struct stream_encoder` and references the register, shift, and mask tables.
- Public declarations include digital/analog constructors and exported audio helpers such as `dce110_se_dp_audio_enable()` and `dce110_se_hdmi_audio_setup()`.

## Control Flow
- This header has no runtime execution, but its macros generate the per-ASIC register tables consumed at construction time.
- DC resource code supplies these generated tables to the constructors, and the implementation dereferences them through `REG()` and `FN()` helper macros.
- Function declarations allow other DCE/DC generation code to reuse the common DCE110 audio setup and constructor logic.

## Dependencies
- Includes `stream_encoder.h` for the base object, function-table contract, timing/audio types, and engine identifiers.
- Relies on register-definition macros such as `SRI`, `SR`, and generated register field names supplied by AMD display headers outside this file.
- Provides fallback TMDS mask/shift definitions when a generation-specific header lacks those macros.

## Integration Points
- Serves as the private contract between DCE resource builders and `dce_stream_encoder.c`.
- The register-list macros are typically used in generation-specific resource files to instantiate static register tables.
- The field-list macros must stay synchronized with the C file's register programming paths; missing masks are used to detect unsupported fields on older hardware.

## Risks
- Any wrong register address, shift, or mask silently turns valid C logic into incorrect hardware programming.
- Macro variants are broad and generation-sensitive; adding a field to the implementation without adding it to all relevant lists can create partial ASIC support.
- Fallback TMDS definitions reduce compile failures but can hide missing generated register metadata.

## Test/Build Signals
- Compile failures in users of `SE_COMMON_REG_LIST*` or `SE_COMMON_MASK_SH_LIST*` indicate broken generated-register integration.
- Runtime validation is indirect: successful HDMI/DP mode set, info packets, audio, and source routing depend on these tables being accurate.
- Good build coverage includes configurations using DCE common, SOC-style, and DCN-style register-list macros.
