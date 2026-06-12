# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/Designator.cpp

## Purpose
This file implements utilities for representing and advancing C99/C++20 initializer designators while reordering aggregate initializers.

## Important APIs and Data Structures
`Designator` handles struct fields, array indices, and array ranges. `Designators` stores a `SmallVector<Designator>` with AST context and provides constructors from initializer expressions or `DesignatedInitExpr`.

## Control Flow
Struct designators advance through fields, with unions finishing after one step. Array designators increment index; array ranges convert to the following array index. `Designators` initializes from record or constant array types, enters implicit initializer lists until types match, advances to the next field for each initializer, and formats designator strings like `.field = ` or `[0] = `.

## Dependencies
It depends on `Designator.h`, AST context/expressions, and LLVM raw string streams.

## Integration Points
`ReorderFieldsAction.cpp` uses these utilities when an initializer list has implicit values or designated initializers and must be rewritten with explicit designators in the new field order.

## Risks
Only constant-size arrays are supported. Empty/excess initializer states invalidate the designator list. Type comparisons and implicit list traversal must match Clang semantic initializer structure.

## Test/Build Signals
Tests should cover struct, union, array, array range, nested omitted braces, invalid non-constant arrays, and emitted designator strings.
