# Research: sources/linux/drivers/gpu/drm/amd/display/modules/inc/mod_shared.h

## Purpose
This shared header defines small enums and structures reused by display modules, mainly transfer functions, VRR packet type IDs, and 3D LUT control/settings structures.

## Important APIs/Data Structures
- `enum color_transfer_func` covers common transfer functions such as sRGB, BT.709, PQ, linear, and gamma curves.
- `enum vrr_packet_type` identifies VRR/FreeSync/VTEM packet variants.
- `union lut3d_control_flags` packs 3D LUT and gamut-map control bits into a raw integer.
- `struct lut3d_settings` groups version, flags, luminance bounds, display options, gamut maps, and rotation modes.

## Control Flow
There is no executable flow. The types act as shared contracts between modules such as FreeSync and info-packet generation.

## Dependencies
The header has no include dependencies beyond its include guard and standard type assumptions from surrounding kernel/display headers.

## Integration Points
`mod_freesync.h` and `mod_info_packet.h` include this file for transfer-function and packet-type enums. Other display color-management code can use the LUT settings structures.

## Risks
Bitfield layout in `union lut3d_control_flags` is compiler/ABI-sensitive inside the kernel build configuration. The misspelled `reseved` field is part of the local structure spelling and should not be casually renamed if consumers exist.

## Test/Build Signals
Build signals are type compatibility across modules. Runtime validation is indirect: correct packet transfer-function selection and correct 3D LUT behavior in consumers.
