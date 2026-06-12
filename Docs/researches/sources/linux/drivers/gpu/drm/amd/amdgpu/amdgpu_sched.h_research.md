# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.h

## Purpose
This header declares the AMDGPU scheduler priority conversion and scheduler ioctl entry point.

## Important APIs/Data Structures
It forward-declares `enum drm_sched_priority`, `struct drm_device`, and `struct drm_file`. It declares `amdgpu_to_sched_priority` for converting AMDGPU priority values into DRM scheduler priorities, and `amdgpu_sched_ioctl` for handling scheduler UAPI requests.

## Control Flow
The header has no executable control flow. It exposes the conversion and ioctl functions to AMDGPU ioctl registration and scheduler setup code.

## Dependencies
The header intentionally avoids heavy includes by forward-declaring required DRM types. Implementations depend on DRM scheduler priority definitions and AMDGPU UAPI request structures.

## Integration Points
AMDGPU ioctl dispatch references `amdgpu_sched_ioctl`. Context creation or scheduler setup can use `amdgpu_to_sched_priority` to translate user-visible priorities into DRM scheduler queues.

## Risks
Because only prototypes are present, any mismatch with implementation signatures will fail at build time. The conversion function is declared here but implemented outside the listed source file set, so users of this report should inspect its implementation separately when allowed.

## Test/Build Signals
Build coverage requires all callers to include this header and link against both declared symbols. Runtime validation for this header is indirect through scheduler ioctl tests and priority mapping behavior.
