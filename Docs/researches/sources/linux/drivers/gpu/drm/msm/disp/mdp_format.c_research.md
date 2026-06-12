# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp_format.c

## Purpose
`mdp_format.c` maps DRM pixel formats and modifiers to MSM/MDP hardware format descriptors. It also provides default color-space conversion matrices used by MDP plane programming.

## Important APIs/Data Structures
The central data structures are `static struct csc_cfg csc_convert[]`, `static const struct msm_format mdp_formats[]`, and `static const struct msm_format mdp_formats_ubwc[]`. Macros such as `INTERLEAVED_RGBA_FMT`, `PSEUDO_YUV_FMT`, `PLANAR_YUV_FMT`, and tiled variants generate descriptor entries. Exported functions are `mdp_get_format()` and `mdp_get_default_csc_cfg()`.

## Control Flow
`mdp_get_format()` selects either the linear format table for modifier `0` or the UBWC/compressed table for `DRM_FORMAT_MOD_QCOM_COMPRESSED`, rejects unknown modifiers, then scans for a matching DRM fourcc. `mdp_get_default_csc_cfg()` validates the CSC type and returns a pointer into the static conversion table. The rest of the file is declarative format metadata used later by pipe programming and framebuffer setup.

## Dependencies
The file depends on DRM fourcc and framebuffer definitions, `msm_drv.h`, `mdp_kms.h`, generated MDP common enums for BPC/fetch/chroma values, and DRM logging through `drm_err()`.

## Integration Points
MDP5 plane code uses `struct msm_format` fields for source format registers, unpack order, alpha enable, CSC selection, scaling decisions, and SMP block calculation. Other MSM display paths can use the same format lookup to validate user framebuffers and modifiers. CSC descriptors are consumed by `csc_enable()` in plane programming.

## Risks
Format descriptors must exactly match hardware expectations for element order, bits per component, fetch type, plane count, and tile height. Some UBWC entries intentionally alias unsupported native orderings to hardware-supported orderings, which is subtle. Unsupported modifiers or missing fourcc entries return `NULL`, so callers must handle rejection. The CSC matrices are fixed defaults and may not represent every colorimetry/range combination.

## Test/Build Signals
Build validation should include all referenced DRM fourcc constants and MDP generated enums. Runtime signals include successful framebuffer creation and scanout for listed RGB/YUV/UBWC formats, proper error logs for unsupported modifiers/formats, and correct YUV-to-RGB rendering through default CSC.
