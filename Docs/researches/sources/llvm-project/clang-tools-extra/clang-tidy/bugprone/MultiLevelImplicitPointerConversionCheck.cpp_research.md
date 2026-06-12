# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MultiLevelImplicitPointerConversionCheck.cpp

## Purpose
Implements detection of implicit pointer conversions that change nested pointer levels, such as converting through `T **` forms where qualifiers or pointee types can be obscured.

## Important APIs/Data Structures
Defines AST matchers `isMultiLevelPointerConversion` on `ImplicitCastExpr` and `isPointerType` on `QualType`. The option `EnableInC` controls whether the check runs for C code. `getCheckTraversalKind` returns an explicit traversal kind from the implementation.

## Control Flow
The constructor reads `EnableInC`, `storeOptions` persists it, `registerMatchers` finds implicit casts with multilevel pointer conversion semantics, and `check` diagnoses the source and destination types bound as `expr`.

## Dependencies
Depends on `ASTContext` and `ASTMatchFinder`. It uses implicit cast kinds, pointer type traversal, canonical/desugared qualified types, and clang-tidy options.

## Integration Points
Integrated as an AST check with language gating controlled by configuration. Header-level `isLanguageVersionSupported` allows C++ or C depending on `EnableInC`.

## Risks
The check must avoid warning on harmless single-level conversions and must correctly model qualifiers through multiple pointer layers. C enablement can expose many legacy idioms and increase warning volume.

## Test/Build Signals
Tests should cover one-level versus multi-level pointer conversions, const qualification changes, C and C++ language modes, `EnableInC`, explicit casts, null pointer constants, and template contexts. Build signals include traversal-kind and implicit-cast API compatibility.
