# Research: sources/linux/drivers/dma/idxd/sysfs.c

## Purpose
This file implements the IDXD sysfs configuration and discovery surface for devices, work queues, groups, and engines. It defines per-object device types, attribute groups, visibility rules, mutable configuration handlers, and registration/unregistration helpers for the configuration device hierarchy.

## Important APIs/Data Structures
- Device types: `idxd_engine_device_type`, `idxd_group_device_type` via group attribute machinery, `idxd_wq_device_type`, `dsa_device_type`, and `iax_device_type`.
- Registration entry points: `idxd_register_devices()` and `idxd_unregister_devices()`.
- Large families of `show`/`store` handlers expose engine-to-group mapping, group read-buffer/token settings, workqueue mode/type/size/priority/fault behavior, op capability masks, driver names, and top-level device capabilities and status.
- Helpers like `idxd_set_free_rdbufs()`, `total_claimed_wq_size()`, `op_cap_show_common()`, and `idxd_verify_supported_opcap()` centralize repeated accounting and validation.
- Capability- and type-based visibility is enforced by `idxd_group_attr_visible()`, `idxd_wq_attr_visible()`, and `idxd_device_attr_visible()`.

## Control Flow
- Sysfs reads are direct translations of in-memory device state or selected MMIO values, for example workqueue occupancy via `WQCFG_OFFSET(...)` and device errors via the cached `sw_err` bitmap.
- Stores follow a common pattern: parse user input, reject unsupported hardware types or invisible features, require `IDXD_FLAG_CONFIGURABLE`, and usually require the device or WQ to be disabled before mutating state.
- Group attributes manage read-buffer reservations, allowed counts, usage-limit flags, engine/workqueue membership display, traffic class values, and progress limits. Deprecated token aliases map to the read-buffer handlers.
- Workqueue attributes control association to groups, queue mode, size and priority, block-on-fault, threshold, type/name, transfer and batch limits, ATS/PRS disable flags, submission retry count, operation bitmask, and driver binding name.
- Device attributes expose immutable limits and capabilities plus mutable top-level read-buffer limit, command status clear, and event-log size.
- `idxd_register_devices()` adds the parent config device first, then WQ, engine, and group children, unwinding on failure. `idxd_unregister_devices()` unregisters all child devices.

## Dependencies
- Uses `idxd.h` and `registers.h` extensively for object conversions, capability bits, offsets, limits, and type/version checks.
- Depends on Linux device core/sysfs helpers (`struct device_attribute`, attribute groups, `device_add`, `device_unregister`, `sysfs_emit`, visibility callbacks).
- Reads some live MMIO state such as occupancy via `ioread32()` against the device register base.
- Integrates with descriptor submission through the `enqcmds_retries` attribute that configures `submit.c`.

## Integration Points
- The attribute tree is the main userspace control plane for provisioning IDXD engines, groups, and workqueues before enabling the device.
- Capability-driven visibility links sysfs directly to hardware descriptions in `registers.h`, hiding unsupported knobs on IAA devices, older versions, or devices lacking ATS/PRS/op-config/perf-related features.
- The release handlers clean up per-object allocations such as WQ op-capability bitmaps and PASID tracking maps, tying object lifetime to device-core reference counting.
- Device registration/unregistration is a prerequisite for management utilities that configure DSA/IAA instances from userspace.

## Risks
- Configuration state is highly interdependent. Several stores update counters or reservations that must remain globally consistent, such as read-buffer totals and aggregate workqueue size.
- Many stores are gated only by disabled/enabled state and configurability flags; callers elsewhere must ensure eventual hardware programming matches the in-memory sysfs state.
- Deprecated token aliases are still writable and readable, which preserves compatibility but duplicates the surface area to maintain.
- `wq_name_store()` and `wq_driver_name_store()` use `sprintf()` into fixed-size buffers after a length check and trim step; the checks look adequate, but these paths are still user-input-sensitive.

## Test/Build Signals
- Build signals include successful compilation of large attribute tables and exported device types plus register/unregister helpers.
- Runtime signals are standard sysfs behavior: rejected writes return explicit `-EPERM`, `-EINVAL`, `-ENXIO`, or `-EOPNOTSUPP`, and several deprecated paths emit one-time warnings.
- Functional validation comes from userspace being able to enumerate devices, configure disabled queues/groups, observe capability-based attribute visibility, and then enable the device successfully through the broader IDXD stack.
