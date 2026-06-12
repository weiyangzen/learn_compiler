# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/cpu/other.json

## Purpose
This file defines three miscellaneous CPU events for perf's synthetic test SoC. It exercises event fields beyond the minimal name/code pair, including counters, unit masks, and sample-after values.

## Important APIs/Data Structures
The file contains three event objects. Each uses `EventCode`, `Counter`, `UMask`, `EventName`, `SampleAfterValue`, and `BriefDescription`. The aliases are `SEGMENT_REG_LOADS.ANY`, `DISPATCH_BLOCKED.ANY`, and `EIST_TRANS`. The first two include dotted event names with `.ANY`, and all specify counters `0,1` plus a sample-after value of `200000`.

## Control Flow
The file is static input to the pmu-events test build. The generator should preserve the extra hardware-selection fields and expose each event alias in the synthetic CPU event table. There is no metric evaluation or runtime branching in the file.

## Dependencies
The file depends on perf's event schema support for `Counter`, `UMask`, and `SampleAfterValue`. It also depends on test coverage that understands dotted event names and hexadecimal event-code or unit-mask strings.

## Integration Points
These events integrate into the synthetic CPU map under the `other` category. They help exercise parser and generated-table handling for non-cache, non-branch CPU event types and for Intel-style event naming conventions inside test data.

## Risks
The main risk is weakening fixture coverage by removing fields that look optional but exercise parser paths. Dotted event names and `UMask` values must be preserved exactly. The `Counter` field is a string, not an array, so schema consumers should not reinterpret it.

## Test/Build Signals
Useful signals include valid JSON, generated entries for all three aliases, preservation of `Counter`, `UMask`, and `SampleAfterValue`, and no duplicate event codes after unit-mask qualification.
