# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseDefaultMemberInitCheck.cpp

## Purpose
Implements `modernize-use-default-member-init`, moving eligible constructor member initializers into field default member initializers and removing redundant constructor initializers.

## Important APIs/Data Structures
Uses `CXXCtorInitializer`, `FieldDecl`, `CXXRecordDecl`, expression classifiers, `sameValue`, `getValueOfValueInit`, and AST matchers for allowed initializer expressions.

## Control Flow
Matchers bind constructor initializers for fields without in-class initializers and fields with existing in-class initializers. `checkDefaultInit` rejects classes with multiple hand-written constructors, macro fields when configured, computes field insertion text using assignment or braces, copies the initializer range or synthesizes scalar zero values, and removes the constructor initializer. `checkExistingInit` compares semantic literal-like values and removes redundant initializer entries.

## Dependencies
Depends on AST expressions, matchers, lexer end-token locations, and `llvm::TypeSwitch`.

## Integration Points
Registered as `modernize-use-default-member-init`. Options are `UseAssignment` and `IgnoreMacros`.

## Risks
Only a constrained expression set is considered safe. Multiple constructors are skipped because moving an initializer can change constructor-specific behavior. Value comparison is structural and not full constant evaluation.

## Test/Build Signals
Tests should include literals, enum/static/constexpr references, arrays, bit-fields under C++20, unions, multiple constructors, assignment-vs-brace option, macro fields, and redundant initializer removal.
