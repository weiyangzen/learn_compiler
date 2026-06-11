# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-collapse-clause.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-collapse-clause.cpp`
- Purpose: Exhaustive Sema coverage for `collapse`: applicability, uniqueness, constant-expression rules, depth checks, nesting/intervening-code rules, `force:` behavior, and interactions with `device_type`.
- Key symbols/config: Multiple helpers (`three`, `one`, `neg`, conversion structs, templates) drive positive/negative counts; tests cover non-`for` loops, loop-count positivity, too-few nested loops, illegal intervening `while`/`do`/directives, tight nesting without `force`, duplicate `collapse` detection within and across `device_type` regions, and a regression namespace `gh191833`.
- Integration/risk/study notes: This is the most semantically dense loop file and likely maps directly onto complex validator code. The `device_type` region logic and documented `force:` relaxation are especially important because they add nonlocal state to otherwise local loop analysis.
