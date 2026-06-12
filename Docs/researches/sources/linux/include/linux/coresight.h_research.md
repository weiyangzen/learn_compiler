# Research: sources/linux/include/linux/coresight.h

## Purpose
Defines the CoreSight framework interface for trace sources, sinks, links, helpers, platform connection data, device registration, register access abstraction, and tracing path management.

## Important APIs/Data Structures
Important enums classify device types, sink/link/source/helper subtypes, and modes (`CS_MODE_DISABLED`, `CS_MODE_SYSFS`, `CS_MODE_PERF`). Core structures include `coresight_platform_data`, `csdev_access`, `coresight_desc`, `coresight_connection`, `coresight_sysfs_link`, `coresight_trace_id_map`, `coresight_device`, `coresight_dev_list`, and `coresight_path`. Operation tables include sink, link, source, helper, panic, and top-level `coresight_ops`. Access helpers read/write 32-bit, 64-bit, paired, relaxed, and ordered registers. Public APIs cover registration, sysfs enable/disable, timeouts, claim/disclaim, device naming, platform data, connections, driver init/removal, trace IDs, and clock enablement.

## Control Flow
Drivers fill `coresight_desc` and call `coresight_register()`. The framework builds connection graphs from firmware data, creates sysfs links, and enables paths from sources through links to sinks for sysfs or perf mode. Mode transitions use atomic acquire/release operations to prevent concurrent sysfs/perf ownership. Register access dispatches either to MMIO helpers or custom read/write callbacks.

## Dependencies
The header depends on AMBA, platform devices, clocks, device core, I/O accessors, perf events, scheduler types, fwnodes, attributes, bitmaps, atomics, spinlocks, and module infrastructure.

## Integration Points
It is the central contract between CoreSight component drivers, the CoreSight bus, perf ETM support, sysfs controls, firmware graph parsing, trace ID allocation, and panic-time trace synchronization.

## Risks
Connection ownership and mode switching are concurrency-sensitive. Incorrect 64-bit register access on 32-bit builds triggers warning stubs. Firmware graph mistakes can leave orphan components or broken sysfs links. Claim/disclaim and timeout handling must match hardware locking semantics.

## Test/Build Signals
Build CoreSight source, sink, link, helper, AMBA, platform, and perf configurations. Runtime signals include successful graph construction, sysfs and perf path enable/disable, trace ID allocation, register access on MMIO and callback-backed devices, timeout handling, and clean unregister of connected devices.
