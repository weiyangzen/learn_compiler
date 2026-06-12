# Research: sources/linux/arch/x86/boot/vesa.h

## Purpose
Defines the VESA BIOS data structures used by the setup-time VESA probe and mode-setting code.

## Important APIs/Data Structures
- `far_ptr` models the segment:offset pointers returned by the VESA BIOS.
- `struct vesa_general_info` represents the VBE general information block and includes `signature`, `version`, and `video_mode_ptr`.
- `struct vesa_mode_info` captures per-mode geometry, memory layout, linear framebuffer, and color-mask fields.
- `VESA_MAGIC` is the signature constant used to validate VBE presence.

## Control Flow
There is no runtime logic here; callers in `video-vesa.c` fill these packed structs via BIOS INT 10h VESA calls, then interpret their fields to enumerate, select, and describe text or graphics modes.

## Dependencies
Only basic type definitions are needed. The semantics come from the VESA BIOS standard and the BIOS calls in neighboring video code.

## Integration Points
This header is the schema shared between `video-vesa.c` probing, graphics-mode parameter storage, EDID capture, and later kernel framebuffer boot parameters.

## Risks
Packed firmware structures are easy to misuse if field sizes drift or if callers assume more capability than a given VBE version guarantees. The file also mirrors firmware contracts, so invalid BIOS data can still propagate upward.

## Test/Build Signals
Build signal is straightforward header inclusion. Runtime signal is correct parsing of VBE info blocks and usable framebuffer metadata in `boot_params.screen_info`.
