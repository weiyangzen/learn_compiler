# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp_format.h

## Purpose
`mdp_format.h` defines the hardware-facing format descriptor used by MSM MDP display code. It centralizes format flags, component ordering constants, the `struct msm_format` layout, and predicate macros for YUV, DX, linear, tiled, and UBWC formats.

## Important APIs/Data Structures
`enum msm_format_flags` and the `MSM_FORMAT_FLAG_*` macros encode YUV, DX, compressed, tight unpack, and MSB-aligned unpack properties. The anonymous component-order enum maps hardware component slots to G/Y, B/Cb, R/Cr, and alpha. `struct msm_format` stores the DRM fourcc, component BPC values, element order, fetch type, chroma sampling, alpha enable, unpack count, bytes per pixel, flags, plane count, fetch mode, and tile height. Predicate macros include `MSM_FORMAT_IS_YUV()`, `MSM_FORMAT_IS_DX()`, `MSM_FORMAT_IS_LINEAR()`, `MSM_FORMAT_IS_TILE()`, and `MSM_FORMAT_IS_UBWC()`.

## Control Flow
The header is declarative. Runtime code obtains a `struct msm_format` from `mdp_get_format()` and uses these fields/macros to decide pipe capabilities, CSC requirements, scaling/chroma behavior, source register values, and SMP block calculation.

## Dependencies
The header depends on generated `mdp_common.xml.h` for MDP BPC, fetch type, chroma sample, and fetch-mode enums. It is included by `mdp_kms.h` and display implementation files.

## Integration Points
Format descriptors connect DRM framebuffer formats to MDP register programming in plane code and to shared resource calculations in SMP code. The macros provide common tests used across MDP generations and display engines.

## Risks
The struct is a hardware ABI inside the driver; changing field meaning can corrupt scanout. Plane count includes metadata planes for compressed formats, so callers must distinguish DRM plane count from hardware fetch metadata requirements. UBWC detection depends on both fetch mode and compressed flag.

## Test/Build Signals
Compile signals include consistency with generated MDP enums. Runtime signals include correct selection of CSC/scaling paths for YUV, correct compressed/linear detection, and successful scanout of each table-backed format.
