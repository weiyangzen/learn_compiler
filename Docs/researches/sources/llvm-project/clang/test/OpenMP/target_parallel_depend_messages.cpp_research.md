# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_depend_messages.cpp

Source group: `group-005932-d6c141bab028`
Grouped report: `Docs/researches/groups/group-005932-d6c141bab028_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_depend_messages.cpp`
- Purpose: parser/sema diagnostics test for `depend(...)` on `target parallel`.
- Important symbols/configuration: versioned expectations for 4.5/5.0/5.1 (`omp4`, `omp5`, `omp51`); covers missing parentheses/colons, unsupported dependence kinds (`source`, `depobj`, `inoutset` not accepted in older modes), malformed array sections, non-lvalues, incomplete types, function designators, vector elements, and undeclared identifiers.
- Dependencies: pure diagnostic harness using `foo()`, `foobool`, forward-declared `S1`, custom `vector`, VLA-like array-section forms, and `expected-*` comments.
- Integration role: ensures the `target parallel` clause parser shares the same dependence-expression rules as other OpenMP tasking constructs, while preserving version-gated wording.
- Risks/study notes: many cases are syntax-edge regressions; especially useful for learning which expressions count as valid OpenMP dependence designators versus ordinary C++ expressions.
