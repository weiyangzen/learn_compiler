# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_if_messages.cpp

Source group: `group-005946-ebd774b2ad23`
Grouped report: `Docs/researches/groups/group-005946-ebd774b2ad23_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_if_messages.cpp`
- Purpose: semantic/diagnostic test for `if` clauses on `#pragma omp target teams distribute`, including syntax, expression validity, duplicate-clause rules, and directive-name modifier restrictions.
- Configuration: `RUN:` lines test both OpenMP 4.5 (`-fopenmp-version=45`) and default-version behavior, with both `-fopenmp` and `-fopenmp-simd`. Inline `expected-error`/`expected-warning` annotations drive `-verify`.
- Important symbols:
  - `xxx(int argc)`: uninitialized `cond` warning when used in `if(cond)`.
  - `template <class T, class S> int tmain(T argc, S **argv)`: template instantiation expands the same diagnostic surface in dependent contexts.
  - `struct S1`: incomplete type used to confirm non-value operands in `if(...)` are rejected.
  - `foobool(int)` and `foo()`: simple helpers for valid expressions and loop bodies.
- Dependencies visible in source:
  - Clang `-verify` testing.
  - OpenMP clause parsing for plain `if(expr)` and modifier form `if(target: expr)`.
  - Version-sensitive front-end behavior is exercised by separate 4.5/default compile runs, though the file only asserts diagnostics visible in-source.
- Integration role: covers Sema/parser enforcement for composite directive `target teams distribute`, especially the rule that only the `target` modifier is allowed and only one effective `if` clause is permitted in the relevant combinations.
- Risks/regressions this guards:
  - Parser accepting malformed `if` syntax, extra tokens, assignments, or duplicated expressions.
  - Incorrect acceptance of illegal directive-name modifiers such as `teams`, `distribute`, or `for`.
  - Failure to diagnose multiple `if` clauses, especially mixed plain and `target:` forms.
  - Missing uninitialized-variable warnings for `if` conditions in OpenMP clauses.
- Study notes:
  - The file distinguishes two duplicate-clause failure modes: generic “cannot contain more than one `if` clause” and the narrower “cannot contain more than one `if` clause with `target` name modifier”.
  - Template and non-template versions intentionally mirror each other, so the test covers dependent-type parsing without relying on separate files.
  - Cases like `if(argc) if(target: argc)` demonstrate that once a modifier-bearing `if` appears, later `if` clauses become constrained and should trigger “no more `if` clause is allowed`.
