# Research: sources/linux/drivers/hwtracing/coresight/coresight-core.c

## Purpose
This file implements the central CoreSight bus, topology, path, claim, helper, panic, naming, and driver-registration services used by CoreSight components. It coordinates source-to-sink trace paths and provides exported helpers used by individual drivers.

## Important APIs and Data Structures
- `coresight_mutex` serializes sysfs enable/disable and device load/unload operations.
- `struct coresight_node` is the per-path list node wrapping a `coresight_device`.
- Per-CPU `csdev_sink` stores default sinks for percpu sources.
- Claim APIs include `coresight_claim_device[_unlocked]()` and `coresight_disclaim_device[_unlocked]()`.
- Path APIs include `coresight_build_path()`, `coresight_enable_path()`, `coresight_disable_path()`, `coresight_release_path()`, and trace ID assignment.
- Registration APIs include `coresight_register()`, `coresight_unregister()`, `coresight_alloc_device_name()`, `coresight_init_driver()`, and `coresight_remove_driver()`.
- Utility APIs expose timeout polling, register reads/writes, sink lookup, CTI association callbacks, clocks, and ETM trace ID allocation.

## Control Flow
Module init registers the CoreSight bus, initializes ETM perf support, registers a panic notifier, and initializes syscfg. Component drivers call `coresight_register()`, which allocates a `coresight_device`, registers it on the bus, creates perf/sysfs links, and fixes orphan connections. Path building recursively walks output connections from a source to a target sink, grabs runtime PM/device/module references, and constructs a source-to-sink list. Path enable walks the list in reverse so sinks and helpers are enabled before links and sources; disable walks forward after the source and tears down links, sinks, and helpers. Unregister removes CTI associations, sysfs/perf links, topology references, default sink references, platform data, and the bus device.

## Dependencies
It depends on Linux device/bus, mutex, PM runtime, clocks, firmware node, panic notifier, and CoreSight public/private headers. It also integrates with ETM perf, syscfg, CTI association operations, trace ID allocation, and platform data helpers from adjacent CoreSight code.

## Integration Points
Every listed CoreSight driver registers through this core or uses its helpers. CATU, CTI, and CTCU are enabled as helper devices adjacent to trace paths. ETB and dummy sinks/sources expose operations consumed here. Panic handling calls component panic sync hooks. `coresight_get_enable_clocks()` standardizes programming and trace clock acquisition for platform/AMBA drivers.

## Risks
Topology fixup relies on firmware node identity and careful orphan handling; stale or missing fwnodes can leave paths incomplete. Helper enable/disable ordering is subtle because helpers are adjacent to components but not normal path nodes. Reference and runtime PM balance is critical across path-build failures and release. Claim-tag logic treats unexpected self-hosted/external states as busy and can block tracing when firmware or external tools interfere.

## Test and Build Signals
Build signals come from `CONFIG_CORESIGHT` and exported symbol users. Runtime signals include successful bus registration, component registration, sysfs links, default sink discovery, path build/enable/disable through sysfs or perf, trace ID assignment for ETM sources, and panic notifier execution without deadlocks.
