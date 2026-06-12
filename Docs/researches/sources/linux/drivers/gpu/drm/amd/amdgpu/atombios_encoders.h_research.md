# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_encoders.h

## Purpose
`atombios_encoders.h` exposes the ATOM BIOS encoder-control interface used by AMDGPU display code. It is the contract for backlight control, encoder mode setup, DPMS, connector detection, BIOS scratch updates, and DIG/LCD private-info allocation implemented in `atombios_encoders.c`.

## Important APIs/data structures
The header declares backlight register and device helpers, digital-encoder classification, mode fixup, encoder mode lookup, DIG encoder and transmitter setup, eDP panel power, DPMS, CRTC source routing, DIG initialization, DAC/DIG detection, external encoder DDC setup, BIOS scratch updates, and `amdgpu_encoder_atom_dig` allocation helpers. It uses `struct amdgpu_device`, `struct amdgpu_encoder`, `struct drm_encoder`, `struct drm_connector`, `struct drm_display_mode`, `enum drm_connector_status`, and `struct amdgpu_encoder_atom_dig`.

## Control flow
The header has no runtime control flow. It gates inclusion with `__ATOMBIOS_ENCODER_H__` and provides declarations consumed by display initialization, connector probing, and mode-setting code.

## Dependencies
The declarations require AMDGPU and DRM type definitions to be visible to including files. The implementation side depends on ATOM BIOS command tables, DRM connectors/modes, backlight support, ACPI video backlight policy, and AMDGPU display helper structures.

## Integration points
Display encoder setup code includes this header to call the ATOM BIOS implementation during initialization, mode validation/fixup, DPMS state changes, panel power sequencing, and connector detection. The DIG info accessors provide private encoder state used by connector and encoder objects.

## Risks
Because this header publishes firmware-backed procedures with broad side effects, signature drift from the C file would break display builds. Callers must pass initialized DRM/AMDGPU objects; the API does not encode which functions require active connector, CRTC, or `enc_priv` state.

## Test/build signals
The primary build signal is successful compilation of display code that includes this header and links against `atombios_encoders.c`. Runtime validation is indirect through display bring-up, connector detection, DP/eDP operation, and backlight behavior.
