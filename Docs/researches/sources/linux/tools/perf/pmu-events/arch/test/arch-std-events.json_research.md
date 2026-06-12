# Research: sources/linux/tools/perf/pmu-events/arch/test/arch-std-events.json

## Purpose
This file defines a minimal architecture-standard event for perf's test architecture. It provides a shared standard alias, `L3_CACHE_RD`, used by test CPU event files to exercise standard-event reference resolution.

## Important APIs/Data Structures
The file contains one event object with `PublicDescription`, `EventCode`, `EventName`, and `BriefDescription`. Unlike the hardware-specific s390 files, there is no `Unit` field. `EventCode` is hexadecimal string `0x40`, and `EventName` is `L3_CACHE_RD`.

## Control Flow
The file is consumed as part of perf's pmu-events test data. The key flow is reference resolution: another test file can use `ArchStdEvent` to refer to `L3_CACHE_RD`, and the generator or tests should expand that reference to the standard event definition.

## Dependencies
The file depends on perf's support for architecture-standard event tables and test architecture inputs. `test_soc/cpu/cache.json` depends on this file by naming `L3_CACHE_RD` through `ArchStdEvent`.

## Integration Points
This is a fixture for pmu-events behavior rather than a production hardware event map. It integrates with the test SoC cache file and with build/test logic that validates standard event inheritance or expansion.

## Risks
Because the file has only one standard event, deleting or renaming it would immediately break the test fixture that references it. The lack of `Unit` is intentional for an architecture-standard entry, but generic validators must account for that difference.

## Test/Build Signals
Expected signals include valid JSON, successful standard-event reference expansion, and a test confirming that `cache.json` can resolve `ArchStdEvent=L3_CACHE_RD`. A failure here likely indicates a regression in pmu-events standard-event handling.
