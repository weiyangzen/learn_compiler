# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_ordered_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_ordered_messages.cpp`
Purpose: parser/semantic diagnostics for `ordered` on `parallel for`, including plain `ordered` and `ordered(n)` forms.

Important symbols/configuration: `tmain<T,S,N,ST>` and `main` mirror the `collapse` test structure: malformed syntax, integral-constant-expression requirements, positivity, duplicate clause rejection, invalid types, and required loop-nest depth when `ordered(n)` is used.

Dependencies/integration: exercises the OpenMP ordered-clause parser plus semantic linkage between ordered depth and associated loops.

Risks/study notes: very similar to the `collapse` test, but for ordered semantics. Good for comparing how depth-carrying clauses reuse loop-count validation.
