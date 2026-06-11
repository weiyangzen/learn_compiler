# Research: sources/llvm-project/llvm/include/llvm/Target/TargetPfmCounters.td

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetPfmCounters.td`
- Purpose: target-independent TableGen schema for binding hardware performance counter names to scheduler/exegesis concepts.
- Important symbols: `PfmCounter`, `PfmIssueCounter`, `ValidationEvent`, `PfmValidationCounter`, `ProcPfmCounters`, `PfmCountersBinding`, `PfmCountersDefaultBinding`.
- Dependencies: intended for libpfm-facing consumers and `llvm-exegesis`; comments tie `ResourceName` to `ProcResource` names from scheduling models.
- Integration role: allows a target to describe how to measure cycles, uops, issue-port activity, and validation events for benchmark/exegesis workflows.
- Risks/study notes: all counters are stringly typed (`string Counter`), including composite sums, so consistency with libpfm naming is external to this file. `ValidationEvent` numbers are ABI-like identifiers for code referring to `llvm::exegesis::ValidationEvent`.
