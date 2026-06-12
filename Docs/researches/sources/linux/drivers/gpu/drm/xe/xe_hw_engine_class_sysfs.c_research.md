# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.c

## Purpose
`xe_hw_engine_class_sysfs.c` exposes per-hardware-engine-class scheduler properties in sysfs. It lets users read and update job timeout, timeslice, and preemption timeout values, and exposes read-only defaults under a `.defaults` child directory.

## Important APIs/Data Structures
- Public APIs are `xe_hw_engine_class_sysfs_init` and `xe_hw_engine_timeout_in_range`.
- Writable attributes cover `job_timeout_ms`, `job_timeout_min`, `job_timeout_max`, `timeslice_duration_us`, `timeslice_duration_min`, `timeslice_duration_max`, `preempt_timeout_us`, `preempt_timeout_min`, and `preempt_timeout_max`.
- Read-only default attributes mirror the same values under `.defaults`.
- `struct kobj_eclass` connects a sysfs kobject to a `xe_hw_engine_class_intf` and `xe_device`.
- Custom sysfs ops wrap show/store in `guard(xe_pm_runtime)(xe)`.

## Control Flow
- Init creates an `engines` kobject under `gt->sysfs`.
- It walks present hardware engines, skips OTHER/MAX classes, creates one class directory per unique class name, attaches the class interface pointer, creates `.defaults`, then creates writable files.
- Store methods parse `u32`, enforce min/max relationships and global bounds, then update scheduler properties with `WRITE_ONCE`.
- Show methods emit current or default values with `sysfs_emit`.
- Device-managed cleanup removes sysfs files and releases kobjects.

## Dependencies
- Uses Linux kobject/sysfs APIs, DRM managed cleanup, Xe runtime PM, GT/device types, hardware engine class names, and timeout bounds from `xe_hw_engine.h`.
- Relies on `kobj_to_eclass` and `kobj_to_xe` helpers declared in the header.

## Integration Points
- Called from GT sysfs setup after hardware engine classes have been initialized.
- Scheduler and exec queue code read `hwe->eclass->sched_props` to apply updated class properties.
- The `.defaults` directory reports the initial defaults captured during engine early init.

## Risks
- The root `engines` kobject uses the same kobj type as class kobjects, but only class kobjects are valid for attribute show/store through `kobj_to_xe`; attributes are only created on class kobjects.
- Store methods update fields independently; concurrent readers rely on `WRITE_ONCE` but there is no compound transaction across min/current/max.
- Bounds must remain consistent with Kconfig defaults and engine initialization.
- OTHER class is skipped because it is kernel-reserved; exposing it would imply tunability not supported by the implementation.

## Test/Build Signals
- Build coverage requires sysfs/kobject and runtime PM helpers.
- Runtime signals include per-class directories for present user-visible engine classes, writable tunables rejecting out-of-range values, and `.defaults` matching initial scheduler properties.
