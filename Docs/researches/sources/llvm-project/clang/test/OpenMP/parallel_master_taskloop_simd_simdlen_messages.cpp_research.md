# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_simdlen_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_simdlen_messages.cpp`
- Purpose: diagnostics coverage for the `simdlen` clause on `parallel master taskloop simd`.
- Important symbols/configuration: same template harness pattern as `safelen`, with tests for missing parentheses, empty clause, non-ICE expressions, duplicate clauses, invalid identifiers, assignment expressions, and invalid template parameter `N`.
- Dependencies: parser/sema only across `-fopenmp` and `-fopenmp-simd`, C++98/C++11.
- Integration role: ensures `simdlen` obeys the same structural rules as `safelen` for this combined directive and that clause multiplicity/positivity checks fire correctly.
- Risks: duplicates a large amount of clause-parsing coverage, so parser recovery changes often require synchronized updates to both files. The final malformed directive also tests downstream statement-shape diagnostics.
- Study notes: useful as a paired regression with `safelen`; differences should be intentional, not accidental.
