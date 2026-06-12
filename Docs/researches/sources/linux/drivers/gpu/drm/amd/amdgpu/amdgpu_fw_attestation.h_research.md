# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.h

## Purpose
This header declares the firmware-attestation debugfs initialization hook. It lets generic AMDGPU debugfs/device setup call into the attestation feature without exposing record formats.

## Important APIs and Data Structures
The single API is `amdgpu_fw_attestation_debugfs_init(struct amdgpu_device *adev)`. No public attestation record structures are exposed; binary table details stay private to the implementation.

## Control Flow
There is no executable control flow in the header. Callers invoke the initialization function during debugfs setup, and the implementation decides whether the device is supported before creating a file.

## Dependencies
The header includes `amdgpu.h`, so it depends on the full AMDGPU device model. That is acceptable for this narrow internal feature but heavier than a pure forward declaration.

## Integration Points
It connects AMDGPU debugfs initialization to PSP firmware attestation. The created file reads PSP/VRAM-backed records through the implementation in `amdgpu_fw_attestation.c`.

## Risks
Including `amdgpu.h` increases compile coupling. Prototype changes must match debugfs setup callers. Since no stubs are declared here, build configuration must compile the implementation when callers are present.

## Test and Build Signals
Successful AMDGPU builds with debugfs/PSP validate the declaration. Runtime evidence is the conditional creation of the `amdgpu_fw_attestation` debugfs file on supported devices.
