# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_safelen_messages.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_safelen_messages.cpp`
- Purpose: sema/parser test for `safelen` on `distribute simd` and `parallel for simd`, including template-instantiated constant-expression failures.
- Important symbols/configuration: `tmain<T,S,N,ST>()`, `foobool`, incomplete `S1`, and expected diagnostics for missing parentheses, non-ICE arguments, non-positive values, repeated `safelen`, invalid identifiers, and malformed trailing syntax.
- Dependencies: OpenMP clause parser, constant-expression evaluation, template instantiation notes, and the rule that a directive must be followed by a `for` loop.
- Integration role: verifies that `safelen` is accepted only with a strictly positive integral constant expression and that misuse is diagnosed consistently in both generic and templated contexts.
- Risks: parser tests depend on exact recovery behavior, so small parser changes may alter secondary diagnostics or note locations.
- Study notes: the file exercises both direct clause validation and downstream structure validation, including the “statement after pragma must be a for loop” path.
