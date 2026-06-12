# Research: sources/linux/drivers/gpu/drm/xe/xe_observation.h

## Purpose
`xe_observation.h` declares the observation ioctl entry point, sysctl registration helpers, and the global observation privilege flag.

## Important APIs/Data Structures
- `extern u32 xe_observation_paranoid` exposes the global privilege policy.
- `xe_observation_ioctl()` handles top-level observation ioctls.
- `xe_observation_sysctl_register()` and `xe_observation_sysctl_unregister()` manage the sysctl lifecycle.

## Control Flow
The DRM ioctl layer calls `xe_observation_ioctl()`. Module init/exit call the sysctl helpers. Observation backends read `xe_observation_paranoid` before allowing sensitive access.

## Dependencies
The header includes Linux types and forward-declares DRM device and file structures.

## Integration Points
Implemented by `xe_observation.c`. Used by module initialization and observation-capable backends such as OA.

## Risks
Because the paranoid flag is global, callers should not treat it as device-specific policy. Future observation types must update the dispatcher implementation while keeping this public entry point stable.

## Test/Build Signals
Compile coverage catches signature drift. Runtime validation comes from observation ioctl dispatch and sysctl registration.
