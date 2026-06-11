# Research: sources/llvm-project/llvm/include/llvm/Support/CFGUpdate.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CFGUpdate.h`
Defines edge update records (`cfg::Update`) and `LegalizeUpdates`, which canonicalizes a batch of insert/delete operations by canceling opposing updates and enforcing deterministic order. Dependencies include `ArrayRef`, `DenseMap`, `PointerIntPair`, debug streams, and sorting. Main risk is assumption-heavy legalization: repeated inserts or deletes on the same edge are asserted as unbalanced rather than tolerated.
