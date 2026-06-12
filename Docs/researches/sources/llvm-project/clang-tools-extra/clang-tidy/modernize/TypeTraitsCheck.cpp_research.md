# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/TypeTraitsCheck.cpp

## Purpose
Implements `modernize-type-traits`, converting standard traits from `trait<...>::type` or `trait<...>::value` to `_t` and `_v` aliases.

## Important APIs/Data Structures
Defines large `llvm::StringSet` tables for value traits and type traits. Uses polymorphic matchers for `DeclRefExpr`/`DependentScopeDeclRefExpr` named `value`, a `TypeLoc` matcher for `type`, and helpers for dependent/nested-name qualifiers.

## Control Flow
In C++17 mode, the check registers value-template matches; in all supported modes it registers type-template matches. `check` distinguishes concrete and dependent value/type references, verifies the qualifier names a standard trait from the correct set, and emits either `_v` insertion plus qualifier-tail removal or `_t` insertion plus optional `typename` removal.

## Dependencies
Depends on AST matchers, `NestedNameSpecifierLoc`, `TemplateSpecializationTypeLoc`, `Lexer`, and option handling.

## Integration Points
Registered as `modernize-type-traits`. The check is language-gated to C++14, while `_v` conversions require C++17 at matcher registration. Option `IgnoreMacros` suppresses macro diagnostics or fix-its.

## Risks
The trait name tables are manually maintained and may lag new standard traits. Macro handling emits diagnostics without fixes unless ignored. Dependent-name matching is necessarily syntax-sensitive.

## Test/Build Signals
Tests should cover `_t` in C++14, `_v` in C++17, dependent names, `typename` removal, macro behavior, non-std traits, and traits absent from the tables.
