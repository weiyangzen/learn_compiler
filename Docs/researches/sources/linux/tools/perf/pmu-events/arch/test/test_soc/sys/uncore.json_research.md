# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/sys/uncore.json

## Purpose
This file defines synthetic system-level uncore events for perf's test SoC. It exercises system PMU units, compatibility matching, and alternate event-code field names.

## Important APIs/Data Structures
The file contains three event objects. All entries include `BriefDescription`, `EventName`, `Unit`, and `Compat`. The DDR event uses `EventCode`; the CCN event uses `ConfigCode`; and the CMN event uses `EventidCode` plus `NodeType`. Units are `sys_ddr_pmu`, `sys_ccn_pmu`, and `sys_cmn_pmu`. Compatibility values include a plain architecture-like string `v8`, a numeric string `0x01`, and a regular-expression-style pattern `(434|436|43c|43a).*`.

## Control Flow
The file is parsed as test PMU event metadata. Generation and lookup must handle multiple code-field variants depending on the PMU type. Runtime-style filtering may use the `Compat` strings to decide whether an event applies to a given system PMU instance.

## Dependencies
The file depends on perf's schema accepting `ConfigCode`, `EventidCode`, and `NodeType`, not just `EventCode`. It also depends on system uncore PMU matching logic that understands `Compat` values.

## Integration Points
These events integrate with the test SoC system event map under `sys/uncore.json`. They provide coverage distinct from CPU uncore events by modeling PMUs that are discovered or matched at the system level.

## Risks
Generic tools that assume every event has `EventCode` will mishandle two of the three entries. The regex-like `Compat` value must be preserved exactly. Mixing CPU uncore and system uncore assumptions could cause events to be attached to the wrong generated table.

## Test/Build Signals
Useful checks include JSON parsing, generated-table support for all three code-field variants, preserved `Compat` strings, and successful inclusion under the system uncore test map rather than the CPU event map.
