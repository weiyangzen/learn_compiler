# Research: sources/llvm-project/clang/test/OpenMP/target_teams_num_teams_messages.cpp

Source group: `group-005976-3684bba96d6f`
Grouped report: `Docs/researches/groups/group-005976-3684bba96d6f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_num_teams_messages.cpp`
- Purpose: Sema/parser validation for the `num_teams` clause on `target teams`, including missing parentheses, bad types, duplicate clauses, non-value identifiers, and positivity requirements.
- Important symbols/configuration: two `// RUN:` lines cover `-fopenmp` and `-fopenmp-simd`; templated `tmain<T, C>` checks both constant template argument use and misuse of type name `T`; `main` repeats the same diagnostics for non-template code.
- Dependencies: relies on OpenMP clause parsing plus C++ typing rules for integral expressions, ternaries yielding `char *`, unsigned literals like `-10u`, and template instantiation notes.
- Integration role: front-end regression coverage for semantic acceptance/rejection before lowering; complements the codegen file by asserting which `num_teams` expressions are legal to reach codegen.
- Risks: error wording around positivity and type checking can change; unsigned negative-literal acceptance (`-10u`) is subtle and easy to misunderstand when modifying constant-expression handling.
- Study notes: the clause is accepted for arbitrary integral expressions (`argc + argc*z`) but rejects non-integral ones and duplicate `num_teams`; the template cases help distinguish type names from value expressions.
