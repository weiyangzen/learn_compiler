# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_ordered_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_ordered_messages.cpp`
Purpose: validates `ordered` clause behavior specific to `target parallel for simd`.

Important symbols/configuration:
- Bare `ordered` is accepted; any parameterized `ordered(n)` is rejected on this directive.
- Tests malformed syntax, non-constant expressions, duplicate `ordered`, undeclared/type-name misuse, and wrong trailing statement.
- Template `tmain` and `main` provide both dependent and concrete cases.

Dependencies/integration role:
- Confirms directive-specific restriction that `ordered` with a parameter is not permitted here, even though other directives may accept it.
- Exercises parser recovery plus associated-loop diagnostics.

Risks:
- Diagnostic wording combines generic clause parsing with directive-specific prohibition; either side changing can affect matches.

Study notes:
- Good focused file for the distinction between “clause exists” and “that clause form is allowed on this directive.”
