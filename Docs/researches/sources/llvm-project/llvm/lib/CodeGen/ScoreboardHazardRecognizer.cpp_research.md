# Research: sources/llvm-project/llvm/lib/CodeGen/ScoreboardHazardRecognizer.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ScoreboardHazardRecognizer.cpp`
- Purpose: implements itinerary-based hazard recognition using rolling scoreboards of required and reserved functional units.
- Important symbols: constructor computes scoreboard depth and `MaxLookAhead` from itinerary stages; `getHazardType` probes future FU availability; `EmitInstruction` reserves units; `AdvanceCycle`/`RecedeCycle` slide the circular scoreboards; `atIssueLimit` enforces issue width.
- Dependencies: `InstrItineraryData`, `MCInstrDesc`, `InstrStage`, and `ScheduleDAG` for node/instruction access; enabled only when itinerary data is present and non-empty.
- Integration role: scheduler-side hazard recognizer for targets that still use itinerary tables rather than or in addition to more modern scheduling models.
- Risks: reservation is approximate because it only picks one free unit per cycle, not necessarily the same unit across a whole stage; negative `Stalls` handling for bottom-up scheduling and scoreboard-depth assertions are important edge cases.
- Study notes: distinguish `Required` vs `Reserved` FU conflicts: required stages conflict with both scoreboards, reserved stages only with required entries.
