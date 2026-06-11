# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_linear_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_linear_messages.cpp`
Purpose: parser and semantic coverage for `linear(...)`, including OpenMP 5.2 modifier/step syntax.

Important symbols/configuration:
- Tests namespace-qualified names, nested-name-specifier parse pitfalls, zero step warnings, non-integral/non-pointer operands, incomplete types, threadprivate bans, and loop-local interactions.
- `OMP52` mode adds checks for `uval`, `step(...)`, and duplicate step-size modifiers.
- Template helpers `test_template`, `test_warn`, and `foomain` ensure diagnostics in dependent contexts.

Dependencies/integration role:
- Exercises both clause parsing and step semantics for the simd component of the combined directive.
- Confirms target-parallel-for-simd inherits linear restrictions used by `simd`/`for simd`.

Risks:
- Parser diagnostics around `:` vs `::` are particularly syntax-sensitive.
- The file mixes warning and error behavior; note ordering may drift.

Study notes:
- Best single file here for the difference between “legal linear variable” and “legal linear step expression.”
