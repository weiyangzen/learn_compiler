# Research: sources/linux/arch/powerpc/platforms/pseries/dlpar.c

## Purpose
This file is the common Dynamic Logical Partitioning coordinator for pSeries CPU, memory, persistent-memory, and device-tree hotplug events. It parses RTAS configure-connector payloads into dynamic device-tree nodes, manages DRC acquire/release state, routes hypervisor error logs to resource-specific handlers, and exposes a sysfs command interface for manual DLPAR operations.

## Important APIs/data structures
`struct cc_workarea` models the RTAS configure-connector work area layout. `dlpar_configure_connector()` builds dynamic `struct device_node` trees and `struct property` lists from that work area. `dlpar_acquire_drc()`, `dlpar_release_drc()`, and `dlpar_unisolate_drc()` manage DRC allocation/isolation state through RTAS indicators. `handle_dlpar_errorlog()` dispatches `struct pseries_hp_errorlog` resources to `dlpar_memory()`, `dlpar_cpu()`, `dlpar_hp_pmem()`, or device-tree hotplug handlers.

## Control flow
For asynchronous firmware-driven changes, `queue_hotplug_event()` copies an error log into an ordered workqueue item, and `pseries_hp_work_fn()` later calls `handle_dlpar_errorlog()`. For manual control, the sysfs `dlpar` file parses `<resource> <action> <id_type> <id>` strings, fills a temporary `pseries_hp_errorlog`, and routes it through the same handler. Device-tree-only add/remove uses `dlpar_hp_dt_add()` or `dlpar_hp_dt_remove()`: look up a target DRC, call `configure-connector`, attach or detach nodes through `of_changeset`, and apply the changes under device-hotplug locking.

## Dependencies
The file depends on RTAS services, RTAS work-area helpers, device-tree dynamic reconfiguration helpers, generic hotplug serialization, and peer resource handlers declared in `pseries.h`.

## Integration points
CPU hotplug, memory hotplug, and PMEM hotplug files use this common layer for DRC state transitions and event dispatch. The sysfs command interface hangs off `kernel_kobj`, while firmware-originated events enter via workqueue processing.

## Risks
Dynamic node parsing allocates and assembles complex tree state from firmware buffers, so malformed RTAS payloads can fail in many places. Manual sysfs parsing is deliberately permissive but only lightly validated. Error handling often relies on best-effort cleanup across partially attached or detached trees, which is inherently fragile under hotplug failure conditions.

## Test/build signals
`machine_device_initcall(pseries, dlpar_sysfs_init)` creates the sysfs entry and workqueue during pSeries boot. Validation signals include successful manual `dlpar` commands, correct processing of queued hotplug events, and consistent OF attach/detach behavior without leaked dynamic nodes.
