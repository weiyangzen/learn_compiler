# Research: sources/linux/drivers/hwtracing/coresight/coresight-cti-platform.c

## Purpose
This file parses firmware-described CTI topology and trigger metadata. It supports Arm v8 architectural CTI connections, implementation-defined trigger connection child nodes, CTM ID properties, CPU affinity, and associated CoreSight device references.

## Important APIs and Data Structures
- Device-tree property names cover trigger connection nodes, associated CoreSight devices, input/output signal lists, signal types, filters, connection names, and CTM IDs.
- `cti_plat_get_cpu_at_node()` and `cti_plat_get_node_name()` derive CPU affinity and stable association names.
- `cti_plat_create_v8_connections()` creates standard PE and optional ETM trigger connections.
- `cti_plat_create_connection()` parses one implementation-defined `trig-conns` child.
- `cti_plat_get_hw_data()` chooses architectural or implementation-defined parsing and adds a default connection if none are present.
- `coresight_cti_get_platform_data()` returns an empty CoreSight platform-data object plus CTI-specific parsed state in `cti_drvdata`.

## Control Flow
CTI core probe calls `coresight_cti_get_platform_data()`. The function allocates minimal CoreSight platform data, reads CTI hardware/topology data into `drvdata`, and returns platform data for normal CoreSight registration. For v8-compatible nodes, the parser requires a CPU phandle, creates PE triggers, optionally creates ETM triggers from `arm,cs-dev-assoc`, and filters PE external debug request output. Otherwise, it iterates child nodes named `trig-conns`, reads signal indexes/types/filter masks, resolves CPU or CoreSight device association, and adds connection entries.

## Dependencies
It depends on firmware node APIs, Open Firmware helpers when enabled, CoreSight lookup by fwnode, `dt-bindings/arm/coresight-cti-dt.h` signal type constants, and CTI core allocation/connection helpers.

## Integration Points
Parsed trigger connections are consumed by `coresight-cti-core.c` for sysfs creation, helper association, and trigger-use validation. Dynamic sysfs displays the names, signal bitmaps, and signal type labels produced here. CoreSight device association is resolved immediately if the target is already registered or deferred by name for later CTI/core fixup.

## Risks
Signal counts greater than hardware `nr_trig_max` reject the connection. Missing CPU phandles on architectural CTIs reject v8 setup. Fewer type entries than signal entries default to `GEN_IO`, which may reduce semantic precision. Deferred association depends on node full names, so firmware naming changes can break later matching.

## Test and Build Signals
Build signals include DT binding constants and optional OF helpers. Runtime validation includes CTI devices with architectural and implementation-defined nodes, correct `nr_trigger_cons`, `triggersN` sysfs content, expected CTM ID, and association links to CPUs or CoreSight devices.
