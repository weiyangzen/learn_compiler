# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NonZeroEnumToBoolConversionCheck.cpp

## Purpose
Implements detection of conversions from enum types that have no zero-valued enumerator to `bool`, because such conversions always evaluate to true for all named enum values.

## Important APIs/Data Structures
Defines `isCompleteAndHasNoZeroValue` for `EnumDecl`. The check stores `EnumIgnoreList` parsed from options and binds the cast as `cast` and enum declaration as `enum`.

## Control Flow
The constructor parses ignore patterns, `storeOptions` serializes them, `isLanguageVersionSupported` gates the check, `registerMatchers` finds implicit casts from complete no-zero enums to bool outside ignored names, and `check` emits a warning plus a note at the enum definition.

## Dependencies
Depends on matcher utilities, options utilities, `ASTContext`, and `ASTMatchFinder`. It uses enum declarations, implicit casts, regex-like listed-name matching, and diagnostic notes.

## Integration Points
Integrated as a configurable AST check. `EnumIgnoreList` gives users a way to suppress enums that intentionally model truthy values.

## Risks
The check assumes the absence of a zero enumerator makes conversion semantically suspicious, but enum objects can still hold zero through casts or invalid values. Ignored-name matching quality affects warning precision.

## Test/Build Signals
Tests should cover scoped and unscoped enums, zero and non-zero enumerators, explicit/implicit bool contexts, ignored enum patterns, incomplete enums, and note locations. Build signals include option parsing and enum matcher compatibility.
