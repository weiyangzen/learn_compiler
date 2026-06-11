# Research: sources/llvm-project/llvm/lib/MC/MCSymbolGOFF.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCSymbolGOFF.cpp`
- Purpose: maps generic `MCSymbolAttr` values onto GOFF symbol properties such as indirection, code/data kind, OS/XP linkage, external/weak, and hidden state.
- Integration/risk/study notes: many attributes are explicitly unsupported and return `false`, so caller-side behavior matters; weak forms are normalized to external+weak, making this file the policy bridge from target-independent symbol attributes to GOFF representation.
