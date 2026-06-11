# Research: sources/llvm-project/llvm/include/llvm/Target/TargetItinerary.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetItinerary.td`
- Purpose: target-independent DSL for itinerary-based instruction scheduling, especially for in-order machines with detailed pipeline/resource constraints.
- Important symbols/configuration: `FuncUnit`, `Bypass`, `ReservationKind` (`Required`, `Reserved`), `InstrStage`, `InstrItinClass`, `InstrItinData`, `ProcessorItineraries`, and combo-unit helpers (`ComboFuncData`, `ComboFuncUnits`). `NoItinerary` and `NoItineraries` are special markers for instructions/processors without itinerary data.
- Dependencies: depends on instruction classes and processor/subtarget schedule consumers; generated schedulers/hazard recognizers consume these records.
- Integration role: targets define named itinerary classes and bind each to per-processor stage/resource/latency data. This feeds hazard recognizers, packetizers, and latency modeling for itinerary-based schedulers.
- Risks: itinerary semantics are precise and order-sensitive; mistakes in stage cycles, `TimeInc`, bypass lists, or packetizer namespace partitioning can mis-model hazards or bundle legality. Comments note namespace separation is required when FU IDs would otherwise collide.
- Study notes: `InstrStage` plus `InstrItinData` are the essential pair. The rest is packaging for per-processor lookup and automaton generation.
