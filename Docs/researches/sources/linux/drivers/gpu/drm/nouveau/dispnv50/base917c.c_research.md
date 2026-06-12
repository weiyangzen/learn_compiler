# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base917c.c

## Purpose
This file defines 917c-class base-channel construction by reusing the 907c implementation with an expanded and reordered DRM format list.

## Important APIs/Data Structures
- `base917c_format[]` lists accepted primary-plane formats, adding XRGB/ARGB 2101010 variants while retaining C8, RGB565, 1555, 8888, BGR variants, and FP16 formats.
- `base917c_new()` calls `base507c_new_()` with the exported `base907c` function table and the 917c format list.

## Control Flow
Construction is the only control flow. When the class dispatcher selects a GK104/GK110-class base channel, this constructor creates the primary window using 907c methods but advertises the 917c format array.

## Dependencies
It depends on `base.h` for the shared constructor and `base907c` function table, and on `atom.h`/DRM FourCC symbols for format definitions.

## Integration Points
`nv50_base_new()` selects this constructor for GK104 and GK110 base-channel classes. It integrates with the same atomic, LUT, CSC, and image method paths as `base907c.c`.

## Risks
Because behavior is inherited from `base907c`, any 917c-specific method differences beyond format support would be missed. Format advertisement must match what the 907c-style emitter and hardware actually accept.

## Test/Build Signals
Signals include successful primary plane creation on 917c-class hardware and atomic test-only commits for each advertised format, especially XRGB2101010/ARGB2101010 and FP16 formats.
