# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/outp.h

## Purpose
Declares the NVIF output wrapper and high-level output operations for detection, EDID, acquisition, inheritance, backlight, LVDS, HDMI, infoframes, DP, MST, and HDCP.

## Important APIs/Data Structures
- Structs: `nvif_disp`, `nvif_outp`, `nvif_object`, `nvif_outp_infoframe_v0`, `nvif_outp_dp_rate`.
- Enums: `nvif_outp_detect_status`.
- Functions/prototypes: `nvif_outp_ctor`, `nvif_outp_dtor`, `nvif_outp_detect`, `nvif_outp_edid_get`, `nvif_outp_load_detect`, `nvif_outp_acquire_dac`, `nvif_outp_acquire_sor`, `nvif_outp_acquire_pior`, `nvif_outp_inherit_rgb_crt`, `nvif_outp_inherit_lvds`, `nvif_outp_inherit_tmds`, `nvif_outp_inherit_dp` and 13 more.
- Macro/register families: `NVIF_OUTP_DDC`.
- Defines 1 non-guard macro entries in this header.

## Control Flow
Callers construct the wrapper object through `nvif_outp_ctor`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `nvif/object.h`, `nvif/if0012.h`, `drm/display/drm_dp.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_disp`, `nvif_outp`, `nvif_object`, `nvif_outp_infoframe_v0`, `nvif_outp_dp_rate`; functions `nvif_outp_ctor`, `nvif_outp_dtor`, `nvif_outp_detect`, `nvif_outp_edid_get`, `nvif_outp_load_detect`, `nvif_outp_acquire_dac`, `nvif_outp_acquire_sor`, `nvif_outp_acquire_pior` and 17 more.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.
