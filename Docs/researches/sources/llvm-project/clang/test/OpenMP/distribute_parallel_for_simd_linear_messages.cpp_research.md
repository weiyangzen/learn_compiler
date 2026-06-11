# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_linear_messages.cpp

Source group: `group-005861-dc2f994c1298`
Grouped report: `Docs/researches/groups/group-005861-dc2f994c1298_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_linear_messages.cpp`
Purpose: parser and semantic coverage for the `linear` clause on `distribute parallel for simd`, with emphasis on the rule that distribute directives only allow loop iteration variables in `linear`. The `RUN:` lines add an OpenMP 5.2 mode (`OMP52`) to validate newer `linear` modifier/`step(...)` syntax diagnostics.

Important symbols/configuration: `test_linear_colons()` stresses colon parsing and nested-name-specifier ambiguities using local `B`, struct `B`, `B::ib`, `B::bfoo()`, `::z`, and `X::x`. Template functions `test_template` and `test_warn` check type legality and zero-step warnings. The second half mirrors the lastprivate test style with `S1`..`S5`, `threadprivate` globals, and `foomain<int,char>`/`main` to verify malformed syntax, illegal types, threadprivate rejection, and loop-variable-only enforcement. Under `OMP52`, `linear(i: step(...))` and modifier multiplicity are explicitly tested.

Dependencies/integration role: this file targets Clang’s clause parser, semantic checks for linear-step expressions, OpenMP version gating, and diagnostic recovery. It also verifies that templated code still produces correct instantiation notes and that C++ name lookup errors are preserved while parsing OpenMP clause syntax.

Risks/study notes: the overloaded use of `B` as both type and variable is intentional and easy to misread; it is there to pin parser behavior around `:` vs `::`. A key invariant is that even otherwise-valid integral/pointer linear candidates are rejected on `distribute` unless they are actual loop iteration variables.
