# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_safelen_messages.cpp

Source group: `group-006006-01da8d1073d3`
Grouped report: `Docs/researches/groups/group-006006-01da8d1073d3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_safelen_messages.cpp`
Purpose: diagnostic test for the `safelen(...)` clause on `teams distribute parallel for simd`, covering syntax, constant-expression rules, positivity constraints, and duplicate-clause rejection.

Important symbols/configuration:
- `RUN:` matrix checks both `-fopenmp` and `-fopenmp-simd`, plus C++98/C++11.
- `tmain<T, S, N, ST>()` provides template-dependent cases:
  - `argc` tests non-constant expression rejection.
  - `ST` and `N` test dependent constants and positivity.
  - `S` and `argv[1]=2` test non-value/non-integral expression failures.
- Main checks include:
  - missing parentheses or expressions after `safelen`,
  - extra trailing tokens,
  - multiple `safelen` clauses on one directive,
  - non-ICE expressions such as `foobool(argc)` or ternaries depending on runtime values,
  - non-positive values like `-5` or template parameter `N` when instantiated as `-1`,
  - valid positive constant cases such as `safelen(4)` and `((ST > 0) ? 1 + ST : 2)`.
- The deliberately malformed `safelen(safelen(tmain<...>` case also checks parser recovery and the “statement after pragma must be a for loop” diagnostic.

Dependencies:
- Clang OpenMP parser/sema for clause expression handling.
- C++ constant-expression rules, including language-mode differences called out by the `#if __cplusplus <= 199711L` blocks.

Integration role:
- Guards clause validation logic for a simd-specific scheduling/safety property that must remain compile-time evaluable and strictly positive.

Risks:
- Another wording-sensitive `-verify` test; C++98 vs newer constant-expression wording is explicitly depended on.
- Template instantiation notes are part of expected output, so even small recovery-path changes can ripple.

Study notes:
- This file is narrower than the reduction test: almost every case is about “is the `safelen` argument a valid positive ICE?” plus duplicate-clause rules.
- The instantiation at the end (`tmain<int, char, 12, 4>`) is the main positive path; the malformed `tmain<int, char, -1, -2>` call is there for error propagation, not execution.
