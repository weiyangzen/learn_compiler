# Research: sources/linux/drivers/hwtracing/coresight/coresight-dummy.c

## Purpose
This file implements simple CoreSight dummy source and dummy sink platform devices. They provide topology endpoints for testing or describing trace paths without a real trace-producing or trace-consuming hardware block.

## Important APIs and Data Structures
- `struct dummy_drvdata` stores the parent device, registered CoreSight device, and source trace ID.
- Dummy source operations implement enable, disable, and trace ID retrieval.
- Dummy sink operations implement enable and disable stubs.
- `traceid` sysfs attribute exposes the dummy source trace ID.
- `dummy_probe()` selects source or sink behavior from the compatible string and registers the CoreSight device.

## Control Flow
Probe allocates driver data and checks the OF compatible string. For dummy sources, it allocates a CoreSight source name, sets source subtype, installs source ops and trace ID sysfs group, and either reserves a static trace ID from firmware or allocates a system trace ID. For dummy sinks, it allocates a sink name and installs sink ops. Both paths obtain CoreSight platform data, register with the CoreSight core, and enable runtime PM. Remove releases any valid trace ID, disables runtime PM, and unregisters the CoreSight device.

## Dependencies
The driver depends on platform device and OF matching, CoreSight registration/platform-data helpers, PM runtime, and CoreSight trace ID allocation helpers.

## Integration Points
Dummy devices participate in normal CoreSight topology and path building. A dummy source can provide `path->trace_id` through the core trace ID callback, while a dummy sink can be selected as a path endpoint. The trace ID sysfs attribute helps users verify assigned IDs.

## Risks
The enable/disable functions do not program hardware, so successful paths do not prove trace data movement. Dummy source mode ownership relies on `coresight_take_mode()` and `coresight_set_mode()` but has no additional refcounting. Static trace ID allocation must be released on probe failure and remove to avoid leaking IDs.

## Test and Build Signals
Runtime signals include successful probe for `arm,coresight-dummy-source` or `arm,coresight-dummy-sink`, visible CoreSight devices, readable dummy source `traceid`, and successful path enable/disable through sysfs or perf topology tests.
