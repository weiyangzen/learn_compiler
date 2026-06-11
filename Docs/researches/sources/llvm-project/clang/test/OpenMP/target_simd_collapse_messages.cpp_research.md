# Research: sources/llvm-project/clang/test/OpenMP/target_simd_collapse_messages.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_collapse_messages.cpp`
Purpose: negative parser/sema coverage for `collapse` on `target simd` in both template and non-template contexts. Important symbols are `tmain`, `foobool`, and `main`, which drive errors for missing parentheses, non-ICE arguments, non-positive counts, duplicate clauses, bad type references, and mismatched loop nesting; integration role is diagnostic enforcement for clause parsing and associated-loop counting, with risk mainly in exact wording/count of expected diagnostics.
