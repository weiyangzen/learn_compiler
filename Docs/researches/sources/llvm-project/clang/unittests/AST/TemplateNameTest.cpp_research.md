# Research: sources/llvm-project/clang/unittests/AST/TemplateNameTest.cpp

Source group: `group-006107-593f2d849787`
Grouped report: `Docs/researches/groups/group-006107-593f2d849787_research.md`

## `sources/llvm-project/clang/unittests/AST/TemplateNameTest.cpp`
Purpose: tests printing and representation of `TemplateName`, especially around qualified names and `using`-introduced templates.

Important symbols/configuration:
- `printTemplateName(TemplateName, const PrintingPolicy&, TemplateName::Qualified)` is the central helper; it serializes via `TemplateName::print`.
- Tests distinguish `TemplateName::Qualified::AsWritten` vs `TemplateName::Qualified::None`.
- Assertions inspect `TemplateName::Kind`, especially `QualifiedTemplate`, and verify `getAsUsingShadowDecl()`, `getAsTemplateDecl()`, and `getAsQualifiedTemplateName()` relationships.

Dependencies:
- `ASTPrint.h` for AST-building/printing helpers.
- AST matching via `templateArgumentLoc()` and `templateSpecializationTypeLoc()`.
- `tooling::buildASTFromCode` / `buildASTFromCodeWithArgs` for C++17 deduction tests.
- LLVM raw stream APIs for string rendering.

Integration role:
- Verifies how template names survive parsing in different syntactic positions:
  - template arguments (`X<std::vector>`, `X<vector>`, `X<absl::vector>`)
  - `TemplateSpecializationType`
  - `DeducedTemplateSpecializationType`
- Confirms Clang preserves `using`-shadow identity even when printed names may collapse to plain `vector`.

Risks:
- Semantics depend on subtle AST representation choices: qualified-ness may live in `TemplateName` or in an enclosing `ElaboratedType`.
- Tests assume `match(...).front()` returns the intended node; additional matching nodes could make them fragile.

Study notes:
- Key nuance: a visible `absl::vector` can still materialize as a `QualifiedTemplate` with a `UsingShadowDecl` underneath.
- The comments highlight an important AST modeling distinction: qualifiers for specialization types may be carried by the surrounding type node rather than by the inner `TemplateName`.
