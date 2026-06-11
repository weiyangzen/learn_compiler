# Research: sources/llvm-project/clang/test/Modules/specializations-lazy-load-parentmap-crash.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/specializations-lazy-load-parentmap-crash.cpp`
Purpose: same parent-map lazy-load regression, but triggered via UBSan code generation instead of the static analyzer. Important symbols mirror the analyzer test; the triggering pattern is `while (i--) some();`. Integration role is stable specialization iteration during sanitized compilation.
