# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/cpu/cache.json

## Purpose
This file tests perf's `ArchStdEvent` reference mechanism for CPU cache events. Instead of defining a full event object locally, it imports or references the standard `L3_CACHE_RD` event from the test architecture standard-event file.

## Important APIs/Data Structures
The file contains one JSON object in an array. The only field is `ArchStdEvent`, with value `L3_CACHE_RD`. This intentionally differs from ordinary event records that specify `EventName` and `EventCode` directly.

## Control Flow
The relevant flow is build-time resolution. The pmu-events generator sees the `ArchStdEvent` key, looks up the named standard event, and produces an event entry based on that shared definition. The file therefore exercises indirection rather than raw event parsing.

## Dependencies
The file depends directly on `arch/test/arch-std-events.json` containing `L3_CACHE_RD`. It also depends on pmu-events generator support for standard-event lookup and expansion.

## Integration Points
This is a focused fixture for the test SoC CPU event map. It connects the test SoC cache category to the architecture-standard event table and helps validate that standard events can be reused by model-specific event files.

## Risks
The primary risk is broken reference resolution if `L3_CACHE_RD` is renamed or removed. Generic report or validation tools that expect every object to have `EventName` may incorrectly flag this file unless they understand `ArchStdEvent`.

## Test/Build Signals
Signals should include JSON validity and a pmu-events test that resolves `ArchStdEvent=L3_CACHE_RD` to the standard event definition. A generated output should contain the resulting cache-read event rather than a literal unresolved `ArchStdEvent` placeholder.
