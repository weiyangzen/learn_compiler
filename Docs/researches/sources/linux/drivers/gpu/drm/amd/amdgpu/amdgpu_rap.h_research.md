# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.h

## Purpose

`amdgpu_rap.h` declares the RAP debugfs initializer used by AMDGPU debug setup code.

## Important APIs/data structures

- `amdgpu_rap_debugfs_init(struct amdgpu_device *adev)` creates the RAP debugfs test file when the RAP TA context is initialized.
- Includes `amdgpu.h` for `struct amdgpu_device`.

## Control flow

Debugfs setup code includes this header and calls `amdgpu_rap_debugfs_init`. The implementation performs the runtime check for RAP availability and creates `rap_test` if appropriate.

## Dependencies

- Depends on AMDGPU core declarations and the implementation in `amdgpu_rap.c`.
- Runtime behavior depends on PSP RAP TA initialization.

## Integration points

- Integrated with AMDGPU debugfs initialization.
- The exported initializer bridges debugfs setup to PSP RAP validation support.

## Risks

- The header does not conditionally compile the prototype on debugfs; callers must rely on the implementation and build configuration around the C file.
- The initializer is useful only after PSP/RAP context initialization has run.

## Test/build signals

- Compile coverage verifies the prototype and inclusion of `amdgpu.h`.
- Runtime coverage is visible through the `rap_test` debugfs file on RAP-capable initialized devices.
