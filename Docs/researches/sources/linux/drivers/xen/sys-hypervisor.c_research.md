# Research: sources/linux/drivers/xen/sys-hypervisor.c

## Purpose
This file populates Xen-specific files under the generic hypervisor sysfs kobject. It exposes guest type, Xen version/build metadata, feature and start-flag information, UUID, and optional Xen PMU controls.

## Important APIs and Data Structures
`struct hyp_sysfs_attr` wraps a sysfs attribute with Xen-specific show/store callbacks and optional data. Attribute groups include `version`, `compilation`, `properties`, `start_flags`, and optionally `pmu`. Show helpers call `HYPERVISOR_xen_version()` for version, compile info, capabilities, changeset, platform parameters, pagesize, features, build ID, and guest handle. PMU attributes call `HYPERVISOR_xenpmu_op()`.

## Control Flow
`hypervisor_subsys_init()` assigns Xen sysfs ops to `hypervisor_kobj` in Xen guests. `hyper_sysfs_init()` then creates each sysfs file/group in order and removes earlier groups on failure. Reads allocate temporary buffers where needed, issue Xen version hypercalls, format values into the sysfs buffer, or fall back to xenstore for UUID if the hypercall is unavailable. PMU mode/features are created only for initial domains when configured.

## Dependencies
The file depends on Xen domain detection, Xen version and PMU hypercalls, xenbus for UUID fallback, Linux kobject/sysfs APIs, start flags, and `CONFIG_XEN_HAVE_VPMU` for PMU support.

## Integration Points
Userspace reads `/sys/hypervisor/...` to discover Xen metadata. Xen management or diagnostics tools may use `pmu/mode` and `pmu/features` on dom0. The UUID path integrates with xenstore readiness for older hypervisors or fallback environments.

## Risks
Sysfs init ordering matters because `hyper_sysfs_init()` assumes `hypervisor_kobj` already exists and later error cleanup must match created groups. Binary build IDs are returned raw, not newline-terminated text. UUID fallback can return `-EBUSY` before xenstored is ready. PMU store parsing trusts `len - 1` newline behavior and must reject unknown modes.

## Test and Build Signals
Build requires Xen hypervisor interfaces and sysfs support, with optional VPMU definitions. Runtime signals include populated `/sys/hypervisor/type`, `guest_type`, version and properties groups, accurate start-flag files, UUID availability after xenstore readiness, and working PMU mode/features on dom0 when `CONFIG_XEN_HAVE_VPMU` is enabled.
