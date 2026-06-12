# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/aldebaran.h

## Purpose
`aldebaran.h` declares the public Aldebaran reset lifecycle functions used by AMDGPU ASIC initialization and teardown code.

## Important APIs/Data Structures
- `aldebaran_reset_init(struct amdgpu_device *adev)` allocates and attaches an Aldebaran reset controller.
- `aldebaran_reset_fini(struct amdgpu_device *adev)` releases that controller.
- The header includes `amdgpu.h` so callers have the `struct amdgpu_device` definition.

## Control Flow
This header has no runtime control flow. It exposes function prototypes that are implemented in `aldebaran.c`.

## Dependencies
The only local dependency is `amdgpu.h`. That makes the header part of the broader AMDGPU device-state contract and ties the prototypes to the core device structure.

## Integration Points
ASIC-specific setup code includes this header when it needs to initialize or finalize Aldebaran reset support. The functions bridge from ASIC discovery/init paths into the generic reset-control framework used during GPU recovery.

## Risks
- Because it includes the large central `amdgpu.h`, it inherits broad compile dependencies.
- Prototype drift from `aldebaran.c` would cause compile failures.
- Any caller must pair init and fini to avoid leaking or dangling `adev->reset_cntl`.

## Test/Build Signals
The direct signal is successful compilation of files that include this header and link against `aldebaran.o`. Runtime signal is that Aldebaran devices have `adev->reset_cntl` populated after init and cleared after fini.
