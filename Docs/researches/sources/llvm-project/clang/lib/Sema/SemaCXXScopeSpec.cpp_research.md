# Research: sources/llvm-project/clang/lib/Sema/SemaCXXScopeSpec.cpp

Source group: `group-004965-1d841b651c4a`
Grouped report: `Docs/researches/groups/group-004965-1d841b651c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaCXXScopeSpec.cpp`

Purpose: semantic construction and validation of C++ nested-name specifiers (`A::B::`, `decltype(...)::`, template-id qualifiers, `::`, and Microsoft `super::`), including dependent-scope handling and declarator-scope entry.

Important symbols:
- `computeDeclContext(QualType)` and `computeDeclContext(const CXXScopeSpec&, bool)` map types/scope-specifiers to the `DeclContext` used for lookup.
- `getCurrentInstantiationOf` identifies when a dependent type/specifier refers to the current instantiation.
- `RequireCompleteDeclContext` and `RequireCompleteEnumDecl` ensure lookup contexts are complete enough, including enum-definition visibility / instantiation checks.
- `BuildCXXNestedNameSpecifier` is the main engine: it performs qualified/unqualified lookup, dependent fallback formation, typo correction, ambiguity handling, Microsoft compatibility recovery, and final specifier extension.
- `ExtendNestedNameSpecifier` materializes the proper `TypeLoc`/`NestedNameSpecifierLoc` for type-based qualifiers.
- `ActOnCXXNestedNameSpecifier*` overloads build specific forms: ordinary identifiers, `decltype`, indexed pack types, and template-id qualifiers.
- `ShouldEnterDeclaratorScope`, `ActOnCXXEnterDeclaratorScope`, and `ActOnCXXExitDeclaratorScope` control whether the parser/Sema temporarily enter the qualifier’s declaration context.

Dependencies and integration:
- Uses parser-facing structures like `CXXScopeSpec`, `NestedNameSpecInfo`, `DeclSpec`, `TemplateArgumentListInfo`, and `TypeLocBuilder`.
- Integrates with name lookup, typo correction, missing-import diagnostics, template partial-specialization lookup, and instantiation support.
- Has language-mode branches for C++11 enums, MSVC compatibility, Objective-C context suppression, and SFINAE-sensitive recovery.

Risks / edge cases:
- Dependent lookup is intentionally conservative; when lookup fails in dependent contexts it often fabricates a dependent name type instead of diagnosing. That is correct but subtle.
- The `EnteringContext` path for partial specializations has a noted FIXME around constrained template parameters; diagnostics may be intentionally imperfect.
- C++03 member-access qualified lookup ambiguity is handled separately from C++11, so standard-version regressions are possible.
- Microsoft compatibility recovery can synthesize dependent qualifiers not present in source, which is useful but easy to misread during debugging.

Study notes:
- Read `BuildCXXNestedNameSpecifier` as the primary control-flow hub; most helpers exist to support one phase of that function.
- There are three recurring concerns: “what context are we looking in?”, “is the context complete/visible?”, and “if dependent, should we defer?”
- `SaveNestedNameSpecifierAnnotation` / `Restore...` show how parsed qualifier annotations preserve both semantic rep and location payload.
