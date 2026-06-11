# Research: sources/llvm-project/clang/test/CodeGen/attr-availability-aligned-versions.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-availability-aligned-versions.c`
Purpose: checks whether availability annotations lead to normal declarations or `extern_weak` depending on target OS version relative to introduced versions 19/26/27. Important symbols are `f0`, `f1`, `f2`, and `test`; target matrix includes iOS/tvOS/watchOS 26 and an older iOS 18 case. Integration role is availability-driven linkage lowering; risk is overusing `extern_weak` once deployment target is new enough.
