# Research: sources/llvm-project/llvm/lib/MC/MCSchedule.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCSchedule.cpp`
- Purpose: defines default scheduling behavior in `MCSchedModel`, including static `Default`, latency computation from write-latency tables, reciprocal throughput from proc resources or itineraries, bypass/forwarding helpers, and hidden global scaling of reservation-station buffer sizes.
- Integration/risk/study notes: depends on `MCSubtargetInfo`, `MCInstrInfo`, itinerary data, and `cl::opt`; variant sched classes are resolved through `resolveVariantSchedClass` and fall through to `llvm_unreachable` if unresolved, while `getResourceBufferSize` preserves special sizes `-1/0/1` and truncates scaled results toward zero, so the hidden CLI flag can globally perturb performance modeling without changing target tables.
