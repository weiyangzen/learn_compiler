# Research: sources/linux/drivers/gpu/drm/xe/xe_oa.h

## Purpose
`xe_oa.h` declares the public interface for Xe OA initialization, registration, stream and config ioctls, timestamp frequency reporting, and OA unit lookup for hardware engines.

## Important APIs/Data Structures
- `xe_oa_init()` initializes device-level OA support during probe.
- `xe_oa_register()` exposes metrics sysfs once DRM registration is ready.
- `xe_oa_stream_open_ioctl()`, `xe_oa_add_config_ioctl()`, and `xe_oa_remove_config_ioctl()` implement OA observation operations.
- `xe_oa_timestamp_frequency()` reports the frequency userspace needs to interpret OA timestamps.
- `xe_oa_unit_id()` returns the OA unit id associated with a hardware engine or `U16_MAX`.
- The header includes `xe_oa_types.h` for the shared type definitions.

## Control Flow
Probe initializes OA state, registration exposes sysfs, observation ioctls dispatch into the stream/config entry points, and engine discovery paths call `xe_oa_unit_id()` when reporting engine capabilities.

## Dependencies
The header forward-declares DRM device/file and Xe device/GT/hardware-engine types. The implementation depends on the broader OA, MMIO, BO, and scheduling stack.

## Integration Points
Consumed by `xe_observation.c`, device init/register code, and engine capability reporting. Implemented by `xe_oa.c`.

## Risks
Callers must handle no-op successful init on unsupported platforms: `xe->oa.xe` is the actual availability indicator used internally. Stream/config ioctl wrappers require valid DRM file context and UAPI pointers.

## Test/Build Signals
Compile coverage across observation and device init catches API drift. Runtime signals are OA stream/config ioctl results and metrics sysfs registration.
