# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScoreboardHazardRecognizer.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScoreboardHazardRecognizer.h`

- Purpose: declares a concrete `ScheduleHazardRecognizer` based on itinerary-driven scoreboards for functional-unit hazards.
- Important symbols: `ScoreboardHazardRecognizer` and nested `Scoreboard`, which stores circular-buffer masks of reserved/required function units over future cycles.
- Key state/configuration: recognizer tracks `DebugType`, `InstrItineraryData`, owning `ScheduleDAG`, `IssueWidth`, `IssueCount`, and two scoreboards: `ReservedScoreboard` and `RequiredScoreboard`.
- Dependencies: extends `ScheduleHazardRecognizer`; depends on `MCInstrItineraries`, `InstrStage::FuncUnits`, and bit utilities (`has_single_bit`).
- Integration role: implements `atIssueLimit`, `getHazardType`, `Reset`, `EmitInstruction`, `AdvanceCycle`, and `RecedeCycle` to let schedulers honor target itinerary hazards in both top-down and bottom-up modes.
- Risks: scoreboard depth is expected to be a power of two and indexing relies on that invariant. Comments note that scoreboard cycles always run in forward execution order even for bottom-up scheduling, so direction mismatches are easy to mishandle conceptually.
- Study notes: understand the distinction between “reserved” and “required” unit tracking and why both are needed for itinerary stages.
