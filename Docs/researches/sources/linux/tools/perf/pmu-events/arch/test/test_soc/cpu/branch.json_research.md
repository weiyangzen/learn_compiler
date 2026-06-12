# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/cpu/branch.json

## Purpose
This file defines two branch-prediction test events for perf's synthetic test SoC CPU. It is used as fixture data for pmu-events parsing and generated table behavior.

## Important APIs/Data Structures
The file is a two-entry JSON event array. Each entry has `EventName`, `EventCode`, and `BriefDescription`. The aliases are `bp_l1_btb_correct` with code `0x8a` and `bp_l2_btb_correct` with code `0x8b`. There is no `Unit`, `PublicDescription`, or metric expression.

## Control Flow
The file has no executable flow. Perf's pmu-events build/test path reads the JSON and should emit two ordinary CPU events for the test SoC. Runtime-like behavior in tests is limited to alias lookup and table generation.

## Dependencies
The file depends on the generic event schema allowing compact test entries with only the required fields used here. It also depends on the test architecture layout that groups this under `test_soc/cpu`.

## Integration Points
These aliases integrate with the synthetic CPU event map. They help test that lowercase names, branch-category files, and hexadecimal event codes are preserved correctly through generation.

## Risks
Because this is fixture data, changes can silently weaken test coverage. Removing one entry would reduce coverage of multiple events in one category. Validators must allow the abbreviated schema used by these test events.

## Test/Build Signals
Useful signals include JSON parsing, generated-table inclusion of both aliases, and tests that inspect the synthetic architecture event map. The event codes should remain unique within this file.
