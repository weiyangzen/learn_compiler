# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.h

## Purpose
`amdgpu_vkms.h` declares the minimal interface and shared data for AMDGPU's virtual KMS block. It defines default and maximum virtual display dimensions, the output container type, a CRTC-to-output helper, and the exported IP block descriptor.

## Important APIs/Data Structures
- `XRES_DEF` and `YRES_DEF` define the preferred virtual mode as 1024x768.
- `XRES_MAX` and `YRES_MAX` cap the mode configuration at 16384x16384.
- `drm_crtc_to_amdgpu_vkms_output()` converts a DRM CRTC pointer to the owning `struct amdgpu_vkms_output`.
- `struct amdgpu_vkms_output` embeds `struct amdgpu_crtc`, `struct drm_encoder`, `struct drm_connector`, a vblank period, and a pending vblank event pointer.
- `amdgpu_vkms_ip_block` is declared for registration by the AMDGPU IP discovery/lifecycle code.

## Control Flow
The header has no executable control flow. It supplies constants and layout used by `amdgpu_vkms.c` during output creation, vblank timer handling, mode selection, and IP block registration.

## Dependencies
The embedded types require AMDGPU display and DRM types to be visible to consumers. The conversion macro assumes that the CRTC passed in is `output->crtc.base`, matching the aggregate layout in `struct amdgpu_vkms_output`.

## Integration Points
The header is the contract between AMDGPU's IP block registry and the virtual KMS implementation. Its output struct is stored in `adev->amdgpu_vkms_output` and is used to associate DRM CRTC callbacks with connector/encoder state and vblank timing state.

## Risks
The `container_of` helper is layout-sensitive; changing `struct amdgpu_vkms_output` or passing a non-VKMS CRTC would yield invalid memory. The fixed mode limits and single format support in the C implementation rely on these constants and may be too restrictive for future virtual display use cases.

## Test/Build Signals
Build signals are compile-time type correctness for embedded DRM/AMDGPU structures and the exported `amdgpu_vkms_ip_block`. Runtime signals are indirect: successful virtual output creation, preferred 1024x768 mode selection, and DRM max-width/max-height configuration matching the header constants.
