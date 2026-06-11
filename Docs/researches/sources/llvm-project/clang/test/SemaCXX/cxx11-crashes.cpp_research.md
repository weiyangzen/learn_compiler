# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-crashes.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-crashes.cpp`
Purpose: collection of crash regressions for incomplete types, lambda conversion, auto typo correction, inherited constructors, and undeduced `auto` members. Important symbols: self-containing structs in `rdar12240916`, `function<void()>` lambda conversion failure, `incorrect_auto_type_deduction_for_typo`, and `undeduced_field::Bar::A`. Dependencies are class completeness checks, template constructor viability, typo correction, builtin traits, and layout computation. Integration role: protects error-recovery paths where sema must continue after severe invalidity. Risk/study note: the comments explicitly call out prior crashes, so diagnostic quality is secondary to front-end robustness here.
