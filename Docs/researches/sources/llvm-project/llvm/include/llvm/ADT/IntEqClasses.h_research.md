# Research: sources/llvm-project/llvm/include/llvm/ADT/IntEqClasses.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/IntEqClasses.h`
- Purpose: equivalence-class structure for integers `0..N-1`, with editable and compressed phases.
- Important symbols: `EC` stores either leader links or final class IDs; `NumClasses` distinguishes uncompressed vs compressed state; public API is `grow`, `clear`, `join`, `findLeader`, `compress`, `getNumClasses`, `operator[]`, `uncompress`.
- Dependencies: only `SmallVector` and compiler annotations in this header; implementations are out-of-line.
- Integration role: a compact union-find-like helper for passes that need to merge small integer domains and later freeze them into dense class numbers.
- Risks: several operations are only valid in the uncompressed state, while `operator[]` requires compressed state; comments imply the class leader is always the smallest member before compression.
- Study notes: because definitions are absent here, the key thing to retain is the two-phase model: mutable leader links first, immutable dense renumbering after `compress()`.
