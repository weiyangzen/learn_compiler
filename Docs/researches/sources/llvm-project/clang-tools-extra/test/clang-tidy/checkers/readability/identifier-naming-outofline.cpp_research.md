# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-outofline.cpp

## Purpose
This small test verifies that method renaming works for an out-of-line template method definition and a template call expression. It configures methods to use `CamelCase`.

## Important APIs/Data Structures
The fixtures are `SomeNamespace::Inner::SomeClass`, its templated `someMethod`, the out-of-line definition `SomeClass::someMethod`, and `someFunc`, which calls `S.someMethod<int>()`.

## Control Flow
`someMethod` returns a constant, and `someFunc` constructs `SomeClass` then calls the method. The checker diagnoses the in-class declaration and must rewrite the declaration, the out-of-line definition name, and the call site consistently.

## Dependencies
The test depends on `%check_clang_tidy`, C++20-or-later mode, and inline `MethodCase: CamelCase`.

## Integration Points
It integrates naming diagnostics with C++ name qualification and template-id call syntax. It complements broader member rename tests with a compact out-of-line definition case.

## Risks
Out-of-line definitions can lose association with the original declaration if template or qualification handling changes. A rename that updates only the declaration would leave an unresolved definition or call.

## Test/Build Signals
The `CHECK-MESSAGES` diagnostic on `someMethod` and `CHECK-FIXES` for `SomeMethod` in the declaration, definition, and call are the expected signals.
