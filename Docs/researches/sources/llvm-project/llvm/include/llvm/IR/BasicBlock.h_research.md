# Research: sources/llvm-project/llvm/include/llvm/IR/BasicBlock.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/BasicBlock.h`
- Defines `llvm::BasicBlock`, the core IR node for a straight-line instruction sequence plus CFG edges; it is both a `Value` and an `ilist_node_with_parent<BasicBlock, Function>`.
- Key state is `InstList`, `Parent`, per-function `Number`, and `SubclassOptionalData` bits such as `HasAddressTaken` and `InstrOrderValid`. Construction is private; `BasicBlock::Create()` is the public factory.
- Important APIs cover structural queries (`getTerminator`, `getSinglePredecessor`, `getUniqueSuccessor`), insertion points (`getFirstNonPHIIt`, `getFirstInsertionPt`, `hasInsertionPt`), mutation (`removeFromParent`, `eraseFromParent`, `moveBefore/After`, `insertInto`, `splice`, `splitBasicBlock*`), and PHI/debug upkeep (`removePredecessor`, `replacePhiUsesWith`, debug-marker helpers).
- Debug-info handling is a major theme here: iterators can carry a “head bit”, many friend declarations exist to let `Instruction` preserve `DbgMarker`/`DbgRecord` state, and APIs like `convertToNewDbgValues()`, `flushTerminatorDbgRecords()`, and `reinsertInstInDbgRecords()` show BasicBlock owns part of the debug representation transition logic.
- Integration points: tightly coupled to `Function`, `Instruction`, `SymbolTableList`, `Module`, `DataLayout`, `PHINode`, EH instructions, and generic graph/range utilities. `DenseMapInfo<BasicBlock::iterator>` enables iterator keys that preserve the debug-info head bit.
- Risks/study notes: many methods assume a well-formed block or valid parent/module and assert or invoke UB otherwise; iterator-vs-`Instruction*` distinctions matter because iterators preserve debug position metadata; order validation is intentionally expensive unless invalidated, so transforms must avoid accidental `O(n^2)` assertion paths.
