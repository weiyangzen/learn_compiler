# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineOutliner.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOutliner.h`
- Purpose: declares shared data structures for machine outliner implementations and target hooks.
- Important symbols: `outliner::InstrType` classifies outline legality; `Candidate` represents one candidate sequence with block iterators, call-overhead info, lazy `LiveRegUnits` caches (`FromEndOfBlockToStartOfSeq`, `InSeq`), and availability queries; `OutlinedFunction` groups same-pattern candidates and computes outlining cost/benefit; `GlobalOutlinedFunction` adapts cost accounting for globally matched occurrences.
- Dependencies: `LiveRegUnits`, `MachineFunction`, `MachineRegisterInfo`, `MachineStableHash`.
- Integration role: the contract between generic outliner search/costing and target-specific legality/call/frame construction.
- Risks: candidate liveness helpers require `tracksLiveness()` and assert otherwise; cost/benefit is target-dependent and stored partly per-candidate, partly per-group, so stale call/frame overhead breaks selection quality; ordering `operator<` is reversed by start index to preserve indices during rewriting.
- Study notes: understand the two liveness ranges exactly: inside sequence vs sequence-to-end-of-block; benefit is byte-oriented here, not just instruction count.
