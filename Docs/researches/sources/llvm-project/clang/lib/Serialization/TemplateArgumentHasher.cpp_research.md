# Research: sources/llvm-project/clang/lib/Serialization/TemplateArgumentHasher.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/Serialization/TemplateArgumentHasher.cpp`
- Purpose: computes a stable hash for canonical/non-dependent template argument lists used by serialization-related logic.
- Important symbols/configuration: internal `TemplateArgumentHasher` with `AddTemplateArgument`, `AddType`, `AddDecl`, `AddStructuralValue`, `AddTemplateName`, `AddDeclarationName`; helper `TypeVisitorHelper`; public entry point `StableHashForTemplateArguments`.
- Dependencies: broad AST surface: `TemplateArgument`, `APValue`, declaration/name types, `TypeVisitor`, `IdentifierInfo`, plus `llvm::FoldingSetNodeID` and `TimeTraceScope`.
- Integration role: supplies a deterministic-enough hash over semantic template argument content rather than spelling, for reuse by serialization/module logic.
- Risks: intentionally incomplete for dependent/unstable cases: expression arguments are ignored, `APValue::LValue` and `MemberPointer` hashing returns early because pointer identity is invocation-specific, several `TemplateName` kinds are skipped; collisions are expected/accepted.
- Study notes: type hashing walks structural pieces rather than pointer identity, and declaration hashing includes specialization arguments to reduce collisions for specialized entities.
