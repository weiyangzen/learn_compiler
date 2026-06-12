# Research: sources/linux/drivers/gpu/drm/xe/xe_oa.c

## Purpose
`xe_oa.c` implements Xe Observability Architecture performance streams. It manages OA/OAR/OAC/OAM unit discovery, metric-set configuration, stream open/read/poll/ioctl/mmap operations, OA buffer handling, and dynamic userspace metric config add/remove.

## Important APIs/Data Structures
- Static `oa_formats[]` maps internal OA format names to hardware counter select, report size, UAPI type, header width, counter size, and BC report fields.
- `struct xe_oa_config` stores dynamic metric configs, UUIDs, LRI register arrays, sysfs attributes, kref, and IDR id.
- `struct xe_oa_open_param` accumulates parsed UAPI stream properties before stream creation.
- `struct xe_oa_stream` state is defined in `xe_oa_types.h` and used here for stream lifecycle, OA buffer pointers, syncs, exec queues, forcewake, fences, and configuration.
- Public APIs include `xe_oa_init()`, `xe_oa_register()`, `xe_oa_stream_open_ioctl()`, `xe_oa_add_config_ioctl()`, `xe_oa_remove_config_ioctl()`, `xe_oa_timestamp_frequency()`, and `xe_oa_unit_id()`.

## Control Flow
Device init skips unsupported cases without GuC submission, pre-Gen12 hardware, or SR-IOV VF mode. Supported devices initialize OA units per GT, assign engines to OA units, clear OA control/debug registers, initialize supported format masks, and install managed cleanup. Registration later creates the DRM `metrics` sysfs kobject.

Adding a config validates privilege, copies the UAPI config, validates UUID and register address whitelist, creates a sysfs group named by UUID, then inserts it into `metrics_idr`. Removing a config validates privilege, removes sysfs and IDR entries, and drops the kref.

Opening a stream parses chained user extensions into `xe_oa_open_param`, looks up optional exec queue, applies privilege rules, chooses an OA unit and hardware engine, validates format compatibility, buffer size, wait threshold, syncs, and exclusivity, then allocates an anon inode FD. Stream initialization takes runtime PM/forcewake, allocates a system GGTT OA buffer, creates a kernel exec queue for programming, emits metric config batches, initializes timers/locks, and optionally enables the stream.

Reads and polls use an hrtimer to update cached OA tail state. The read path checks OA status error bits, copies complete reports to userspace, clears report id/timestamp or report bytes to detect unlanded reports, writes OA head pointer, and returns status/error information. Stream ioctls enable/disable collection, reconfigure metric sets with sync signaling, return status, or return buffer info. Release disables and destroys the stream under the GT OA lock.

## Dependencies
The file depends on DRM anon inode/file operations, syncobj and sync entry helpers, UAPI observation and OA property definitions, Xe MMIO and OA registers, BO/GGTT allocation, exec queues and scheduler jobs, forcewake/runtime PM, GuC RC/workarounds, GT MCR writes, observation privilege policy, and SR-IOV checks.

## Integration Points
`xe_observation.c` dispatches OA observation ioctls here. Device probe calls `xe_oa_init()` and later `xe_oa_register()`. Userspace interacts through observation ioctls, stream FDs, `read`, `poll`, stream-specific ioctls, and optional mmap of the OA buffer. Engine code exposes `xe_oa_unit_id()` for OA-capable hardware engines.

## Risks
OA register programming is hardware- and platform-specific; whitelist mistakes can either reject valid metrics or permit unsafe MMIO writes. Stream exclusivity is per OA unit and protected by GT lock. Buffer tail/head logic assumes ordered OA memory writes and must handle non-power-of-two effective circular sizes on Xe2+. Privilege gates depend on `xe_observation_paranoid` and `perfmon_capable()`. Reconfiguration uses delayed fence signaling after batch completion to account for NOA programming latency.

## Test/Build Signals
Build coverage checks UAPI property tables, register definitions, and platform helpers. Runtime signals include `-ENODEV` when OA is unavailable, privilege `-EACCES`, stream open `-EBUSY`, OA status `-EIO`, forcewake timeouts, sysfs `metrics` entries, and successful OA report reads/polls. No local KUnit include is present in this file.
