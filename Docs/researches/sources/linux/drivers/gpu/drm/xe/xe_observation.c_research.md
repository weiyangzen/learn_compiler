# Research: sources/linux/drivers/gpu/drm/xe/xe_observation.c

## Purpose
`xe_observation.c` is the top-level observation ioctl dispatcher and sysctl registration point. It routes observation operations to OA or EU stall implementations and exposes the global privilege policy knob.

## Important APIs/Data Structures
- Global `u32 xe_observation_paranoid` defaults to true and controls whether non-privileged users may access observation data.
- `xe_observation_ioctl()` dispatches `DRM_XE_OBSERVATION_TYPE_OA` and `DRM_XE_OBSERVATION_TYPE_EU_STALL`.
- Internal `xe_oa_ioctl()` routes OA stream open, add config, and remove config operations.
- Internal `xe_eu_stall_ioctl()` routes EU stall stream open.
- `observation_ctl_table[]` defines `/proc/sys/dev/xe/observation_paranoid`.
- `xe_observation_sysctl_register()` and `_unregister()` manage the sysctl table.

## Control Flow
The DRM ioctl passes a `drm_xe_observation_param` to `xe_observation_ioctl()`. Nonzero top-level extensions are rejected. The observation type selects a backend, and the backend switches on `observation_op` to call the specific stream/config function. Module init registers the sysctl, and module exit unregisters it.

## Dependencies
The file depends on Linux sysctl helpers, Xe UAPI observation definitions, OA support, EU stall support, and DRM device/file types.

## Integration Points
`xe_module.c` registers the sysctl during module initialization. DRM ioctl handling calls `xe_observation_ioctl()`. `xe_oa.c` and EU stall code enforce privilege using `xe_observation_paranoid`.

## Risks
The dispatcher only supports explicitly recognized operation/type combinations; unsupported extension use returns `-EINVAL`. The sysctl is global for the module, so changing it affects all Xe devices and observation backends.

## Test/Build Signals
Build coverage verifies UAPI enum names and backend symbols. Runtime signals include sysctl presence under `dev/xe`, correct `-EINVAL` for unsupported combinations, and backend-specific ioctl results.
