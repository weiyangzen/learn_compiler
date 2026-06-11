# Research: sources/llvm-project/llvm/include/llvm/AsmParser/NumberedValues.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/AsmParser/NumberedValues.h`
- Purpose: tiny utility for mapping unnamed numeric IR slots to values while tracking the next legal slot number.
- Important symbols: `NumberedValues<T>` stores `DenseMap<unsigned, T> Vals` and `unsigned NextUnusedID`; API is `getNext()`, `get(ID)`, and `add(ID, V)`.
- Dependencies: only `llvm/ADT/DenseMap.h`; template is generic over stored pointer/value type.
- Integration role: reused by parser state for unnamed globals, local SSA values, and slot persistence (`LLParser`, `PerFunctionState`, `SlotMapping`).
- Risks: `add` asserts `ID >= NextUnusedID` and unconditionally advances `NextUnusedID = ID + 1`; this enforces monotonic insertion order and would reject out-of-order slot definitions in debug builds.
- Study notes: intentionally minimal; it is not a general bidirectional symbol table, only a sparse monotonic slot allocator/lookup.
