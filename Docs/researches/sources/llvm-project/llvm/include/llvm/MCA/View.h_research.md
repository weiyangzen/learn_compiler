# Research: sources/llvm-project/llvm/include/llvm/MCA/View.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/View.h`
Purpose: base class for report generators that observe MCA events. Important symbols: `View` derives from `HWEventListener`, requires `printView` and `getNameAsString`, and optionally supports JSON via `toJSON`/`isSerializable`. Dependencies: `MCInstPrinter.h`, `HWEventListener`, `JSON`, `raw_ostream`. Integration role: views are listener-side consumers of pipeline activity and the primary reporting surface for llvm-mca. Risks/study notes: default `toJSON` is placeholder text, so not every view is meaningfully serializable despite `isSerializable()` defaulting true.
