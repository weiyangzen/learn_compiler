# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/LowerTypeTests.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/LowerTypeTests.h`
- Purpose: exposes both the main type-test lowering passes and several unit-testable helper data structures/algorithms for bitsets and layout.
- Important symbols: `lowertypetests::BitSetInfo`, `BitSetBuilder`, `GlobalLayoutBuilder`, `ByteArrayBuilder`, `DropTestKind`; passes `LowerTypeTestsPass`, `DropTypeTestsPass`, `SimplifyTypeTestsPass`.
- Dependencies/integration: module pass machinery plus summary-index support; helper algorithms deal with layout of type metadata bitsets and combined globals.
- Risks/study notes: this is heavily binary-layout-sensitive. The helper structs are the most important visible content: they reveal how offset sets become compact bitsets/byte arrays and why layout order matters for CFI/type-test lowering.
