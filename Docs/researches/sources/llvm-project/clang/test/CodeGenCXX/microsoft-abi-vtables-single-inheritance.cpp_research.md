# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-single-inheritance.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-single-inheritance.cpp`
Purpose: baseline vftable layout and emission test for single inheritance, overload ordering, destructor slot placement, deleted virtuals, key-method non-emission, and cases with/without forced table use. Important symbols are classes `A` through `V`, the `-fdump-vtable-layouts` output, and the `EMITS-VFTABLE`/`NO-VFTABLE` checks for whether a `??_7...` global is emitted. Integration role: this is the simplest reference point for MS vftable ordering rules before MI/VI complexity; risk is ordering drift for overload groups or incorrect “emit only when needed” behavior, and study should use this file as the baseline before reading the multiple-inheritance suites.
