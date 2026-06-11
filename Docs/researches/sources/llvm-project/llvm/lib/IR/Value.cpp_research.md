# Research: sources/llvm-project/llvm/lib/IR/Value.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/Value.cpp`
Purpose: main implementation of LLVM IR `Value`, including naming, use-list operations, RAUW, pointer stripping, pointer facts, and value-handle notifications.

Important symbols/configuration:
- `UseDerefAtPointSemantics`: hidden command-line flag affecting dereferenceability/freedom reasoning.
- `checkType`: rejects null types and typed pointer scalar types for values.
- Lifetime/name APIs: destructor checks, `deleteValue`, `destroyValueName`, `setNameImpl`, `takeName`, `getNameOrAsOperand`.
- Use queries and manipulations: `hasNUses*`, `hasOneUser`, undroppable-use helpers, `dropDroppableUses`, `dropDroppableUse`.
- RAUW path: `doRAUW`, `replaceAllUsesWith`, `replaceNonMetadataUsesWith`, `replaceUsesWithIf`, `replaceUsesOutsideBlock`.
- Pointer normalization: `stripPointerCasts*`, `stripAndAccumulateConstantOffsets`, `getPointerOffsetFrom`.
- Pointer fact queries: `canBeFreed`, `getPointerDereferenceableBytes`, `getPointerAlignment`.
- `DoPHITranslation`, `reverseUseList`, `isSwiftError`.
- `ValueHandleBase` internals: intrusive handle lists, reallocation repair, delete/RAUW notifications.

Dependencies:
- Almost every core IR abstraction: `Use`, `User`, constants, instructions, metadata, debug info, data layout, typed pointers, value symbol tables, value handles.
- GC-specific logic in `canBeFreed` knows about `"statepoint-example"` and addrspace(1).

Integration role:
- This is the behavioral center of SSA value identity in LLVM IR.
- Provides canonical utilities used by analyses, optimizations, symbol management, debug preservation, and alias/pointer reasoning.
- `ValueHandleBase` mechanisms let external references track deletion/RAUW safely.

Risks:
- Many APIs rely on subtle invariants: matching types in RAUW, no self-containing replacement graphs, valid use-lists, and correct metadata propagation.
- Pointer stripping/offset accumulation intentionally stop at many cases; callers must not overinterpret results.
- `canBeFreed` mixes generic reasoning with collector-specific special-casing.
- `dropDroppableUse` only knows how to rewrite `llvm.assume`-style droppable users; others are unreachable.

Study notes:
- The most important split is between pure SSA use-def maintenance and higher-level pointer reasoning utilities living on the same class.
- `ValueHandleBase` is effectively a second observer graph on top of normal use-lists.
