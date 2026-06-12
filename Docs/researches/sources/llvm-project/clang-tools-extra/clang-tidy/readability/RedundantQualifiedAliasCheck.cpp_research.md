# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantQualifiedAliasCheck.cpp

## Purpose
Implements detection of type aliases that redundantly alias a qualified target with the same unqualified name and can be rewritten as a using-declaration.

## Important APIs/Data Structures
Uses `TypeLocInfo` to pair a `TypeLoc` with qualifier presence. Helpers inspect macro ranges, supported `TypedefTypeLoc`/`TagTypeLoc`, target declarations, declaration contexts, trailing syntax, and using-declaration eligibility. Option `OnlyNamespaceScope` restricts matches.

## Control Flow
`registerMatchers` excludes macros, alias templates, attributes, and aliases in control-flow init statements. It requires a non-dependent, non-elaborated, macro-free type loc with no trailing syntax and a target suitable for a using-declaration. `check` finds the `=` token between alias name and RHS type, diagnoses the redundant alias, and removes the alias identifier and equals token to transform `using X = ns::X;` toward `using ns::X;`.

## Dependencies
Uses local lexer utilities, AST matchers, type location APIs, source manager, and C++ declaration context queries.

## Integration Points
Registered as `readability-redundant-qualified-alias`; paired header exposes the option and C++11 gate.

## Risks
The rewrite is only safe for simple type locs without attributes, templates, elaborated keywords, control-flow init syntax, macros, or trailing type syntax. Class-scope eligibility depends on inheritance from the target context.

## Test/Build Signals
Tests should cover namespace aliases, class-scope inherited targets, non-derived class targets, alias templates, attributes, macros, elaborated types, control-flow init statements, and `OnlyNamespaceScope`.
