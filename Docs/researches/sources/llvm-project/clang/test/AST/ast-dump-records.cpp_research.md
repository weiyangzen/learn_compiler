# Research: sources/llvm-project/clang/test/AST/ast-dump-records.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-records.cpp`
- Purpose: C++ text AST-dump counterpart to the C test, extended with C++ record semantics, inheritance, implicit special members, lambda/full-expression cleanup behavior, and static constexpr initialization.
- Important symbols/config: same record family `A/C/D/E/G`, bases/deriveds `Base1..Derived6`, plus `NonTrivial`, `CheckFullExpression`, `CheckNoCleanup`; `RUN` uses C++17 and PCH round-trip.
- Dependencies: C++17 AST dump, special-member synthesis, inheritance analysis, `ExprWithCleanups`, lambda/object temporary nodes.
- Integration role: locks down `CXXRecordDecl` printer output for `DefinitionData` summaries, implicit record redecls, anonymous members, base specifier rendering, and field initializers that do or do not create cleanup wrappers.
- Risks: very sensitive to any change in special-member analysis or dump wording; base-specifier formatting and cleanup emission are historically easy to perturb.
- Study notes: `A` shows the minimal “trivial POD-like” `DefinitionData`; `C/G` show `has_variant_members` plus anonymous member plumbing; `CheckFullExpression` vs `CheckNoCleanup` is a compact probe for when Clang wraps initializers in cleanup nodes.
