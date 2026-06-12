# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mode.h

## Purpose
`amdgpu_mode.h` defines AMDGPU display/KMS private types and display helper declarations. It covers connectors, encoders, CRTCs, I2C/DDC/AUX, audio, framebuffers, mode-info properties, color-management properties, HPD/pageflip/vblank IRQ enums, PLL data, and display operation callbacks.

## Important APIs/Data Structures
- Conversion macros map DRM base objects to AMDGPU private structs.
- Enums define scaling mode, underscan, HPD IDs, CRTC IRQ types, pageflip IRQs, flip status, connector audio, and dither policy.
- `struct amdgpu_i2c_bus_rec` and `amdgpu_i2c_chan` describe GPIO/hardware I2C and AUX access.
- `struct amdgpu_display_funcs` provides display backend callbacks for watermarks, vblank counters, backlight, HPD, pageflip, and topology construction.
- `struct amdgpu_mode_info` is the central display state container, including properties, CRTCs, planes, audio, firmware flags, color properties, and callback table.
- `struct amdgpu_crtc`, `amdgpu_encoder`, `amdgpu_connector`, and `amdgpu_mst_connector` extend DRM objects with AMD-specific state.

## Control Flow
The header has no implementation flow, but it establishes the structures used by display initialization, mode setting, connector detection, page flips, vblank handling, and KMS property programming. Display implementation files fill `amdgpu_mode_info`, create DRM objects, and call the declared helpers.

## Dependencies
It includes DRM CRTC, encoder, framebuffer, probe helper, DP helper, MST helper, fixed-point, Linux I2C/bitbang/hrtimer, AMDGPU IRQ, FreeSync, DM IRQ params, and DM idle-state manager headers.

## Integration Points
`amdgpu_kms.c` uses CRTC arrays and vblank IRQ mapping from this display model. Display core files use the prototypes for connector/encoder lookup, DDC probing, scanout position, page flipping, framebuffer removal/copy, scaling fixups, and mode config functions. DC/DM code integrates through DM IRQ params, MST connector wrappers, and color property fields.

## Risks
The header is broad and tightly coupled to DRM and AMD display internals. Fixed maximum counts for HPD pins, CRTCs, planes, AFMT blocks, BIOS connectors, and I2C buses must match hardware/backend assumptions. Many pointers in `amdgpu_mode_info` and object structs have external ownership. Color property additions must remain ABI-compatible with userspace expectations.

## Test/Build Signals
Build coverage should include DC, MST, audio, color management, and non-DC configurations. Runtime validation should cover connector detection, HPD, DDC/AUX, page flips, vblank counters, writeback, backlight, audio pins, scaling/underscan properties, and color-management property programming.
