# Research: sources/llvm-project/clang/test/OpenMP/parallel_reduction_messages.c

Source group: `group-005906-6913a923ac29`
Grouped report: `Docs/researches/groups/group-005906-6913a923ac29_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_reduction_messages.c`
- Purpose: Negative parser/semantic test for C OpenMP `parallel reduction` diagnostics.
- Important symbols/configuration: Single `test(int *p)` function deliberately feeds malformed clauses: missing identifiers, unknown modifiers, illegal `inscan` on `parallel`, incomplete-type reduction item `incomplete`, and invalid array syntax `([10])p`. `// expected-*` annotations are the test oracle.
- Dependencies: Uses Clang’s `-verify` diagnostic harness and OpenMP clause parser/semantic analysis; no runtime/codegen dependency.
- Integration role: Guards exact user-facing diagnostics for clause syntax recovery and early semantic validation in C mode.
- Risks: Diagnostic wording/order is intentionally pinned, so parser recovery changes can break the test even if behavior stays correct. The late definition of `incomplete[3]` is deliberate to keep pragma-time type incomplete.
- Study notes: This file is small but useful for seeing how Clang distinguishes parse failures (`expected ')'`) from OpenMP-specific semantic failures (`inscan` allowed only on loop/simd forms).
