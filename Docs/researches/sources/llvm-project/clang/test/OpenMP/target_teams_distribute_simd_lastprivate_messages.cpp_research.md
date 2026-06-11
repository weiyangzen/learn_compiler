# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_messages.cpp

Source group: `group-005967-1ce07601b355`
Grouped report: `Docs/researches/groups/group-005967-1ce07601b355_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_messages.cpp`

- Purpose: negative/diagnostic test for `lastprivate` clause parsing and semantic restrictions on `target teams distribute simd`.
- Configuration: `-verify` runs under default OpenMP, OpenMP 4.0/4.5 (`le45`/`le50` prefixes), and `-fopenmp-simd`. Version gating is used for allocator and `map`-interaction diagnostics.
- Important symbols:
  - `S1` incomplete type; `S2`/`S3`/`S4`/`S5`/`S6` encode constness, mutable fields, private assignment, private/default constructors, and copy-construction edge cases.
  - `h` and `A::x` are `threadprivate`; `B::x` imports the latter through a namespace alias.
  - `foomain<I,C>` replays the same restrictions in template instantiation context.
- Coverage highlights:
  - Parser errors: missing parentheses, empty clauses, malformed comma lists, bogus `allocate(...)` syntax, and bad `conditional:` modifier parsing.
  - Semantic errors: non-variable expressions, incomplete types, const-qualified variables/arrays, static shared members, threadprivate variables, private/firstprivate conflicts, and objects requiring inaccessible constructors or assignment operators.
  - Positive/near-positive cases: plain scalars, references, static locals, and some arrays are accepted where permitted.
  - Version-specific behavior: `lastprivate(k) map(k)` is rejected only for older OpenMP modes (`le45`).
- Dependencies/integration role: drives Clang OpenMP Sema for clause parsing, data-sharing classification, copyability checks, allocator clause validation, and version-conditioned diagnostics.
- Risks:
  - Very dependent on exact wording and note placement of diagnostics.
  - Template instantiation notes are part of the contract, so unrelated Sema note-routing changes can break it.
  - Several tests deliberately layer multiple failures on one pragma, which is useful for coverage but harder to localize when behavior shifts.
- Study notes: `main()` is the primary matrix for user-facing diagnostics; `foomain<S4,S5>` confirms the same checks survive template substitution and delayed instantiation.
