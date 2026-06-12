# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/InvalidEnumDefaultInitializationCheck.cpp

## Purpose
Implements detection of default/zero initialization for enum types that have no zero-valued enumerator, including enum members nested inside arrays or records.

## Important APIs/Data Structures
Defines `isCompleteAndHasNoZeroValue`, `isEmptyInit`, `hasArrayFiller`, and a `TypeVisitor` named `FindEnumMember`. The check stores an `IgnoredEnums` list parsed from options and always adds `::std::errc`.

## Control Flow
The matcher first finds empty initialization expressions whose type is an enum or array of enum without a zero enumerator. A second matcher catches `InitListExpr` array fillers because those implicit expressions are not found directly. `check` resolves missing source locations through parents or constructor initializers, then emits a warning and a note at the enum definition.

## Dependencies
Depends on matcher utilities, options utilities, `ASTContext`, `TypeVisitor`, `ASTMatchFinder`, and `<algorithm>`. It uses `EnumDecl`, `EnumType`, `InitListExpr`, `CXXCtorInitializer`, and parent-map queries.

## Integration Points
Integrated as an AST check with configurable ignore regexes through `IgnoredEnums`. It bridges matcher results with manual type traversal for nested aggregate initialization.

## Risks
The array-filler path notes that it finds only one enum-typed value, not all possible enum members. Source-location recovery for implicit initialization is fragile and can suppress warnings when no valid location is found.

## Test/Build Signals
Tests should cover direct enum value initialization, arrays, records, nested records, unions, constructor member initializers, ignored enum names, `std::errc`, explicit zero enumerators, and invalid source locations. Build signals include `TypeVisitor` and parent AST API compatibility.
