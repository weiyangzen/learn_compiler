# Research: sources/llvm-project/clang/test/CodeGen/sanitizer-module-constructor.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitizer-module-constructor.c`
Purpose: regression test for pass-manager behavior on sanitizer-generated module constructors. Important symbols are struct `a`, globals `d`/`e`, helper `f`, and `h`; the real checks are debug-pass-manager lines showing `SanitizerPass` runs but `LoopSimplifyPass` does not run on `san.module_ctor`. Dependencies are optimized builds with ASan/TSan/MSan/Numerical sanitizer and `-fdebug-pass-manager`; integration role is pipeline hygiene for synthetic ctor functions. Risk/study notes: sanitizer-generated ctors should avoid irrelevant loop passes to prevent regressions like PR42877.
