# Research: sources/llvm-project/clang/test/Analysis/eval-predefined-exprs.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/eval-predefined-exprs.cpp`
- Purpose: predefined-expression evaluation test (`__func__`, `__FUNCTION__`, `__PRETTY_FUNCTION__`, MS extensions).
- Important symbols: template `func`, ordinary `foo`, class `A` ctor/dtor, dependent template member `dependent`.
- Integration/risk notes: verifies exact string-region materialization for normal functions, templates, constructors, destructors, and MS ABI spellings; dependent functions must stay unanalyzed.
