# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_firstprivate_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_firstprivate_messages.cpp`
Purpose: diagnostics for `firstprivate` on `parallel masked`, including parsing, incomplete types, copy-constructor accessibility, threadprivate exclusion, and interactions with enclosing `parallel` clauses. Important cases use classes `S1`-`S6`, references, arrays, static data members, and namespace alias `B::x`; the file also checks uninitialized-value warnings and that loop-local variables may still be firstprivate inside nested constructs. Study note: this is a dense Sema matrix for copy semantics plus data-sharing conflicts, so constructor/access diagnostics are the most fragile areas.
