# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/objc/Inputs/assert/XCTestAssertions.h

## Purpose
This header mocks a subset of XCTest assertion macros for Objective-C clang-tidy tests. It supplies assertion macro expansions without depending on Apple's XCTest framework.

## Important APIs/Data Structures
The key macros are `_XCTPrimitiveAssertEqual`, `_XCTPrimitiveAssertEqualObjects`, `XCTAssertEqual`, and `XCTAssertEqualObjects`. The primitive macros use GNU statement expressions and `__typeof__` to evaluate both expressions into local variables before comparing them.

## Control Flow
Macro expansion creates a statement expression that evaluates two expressions, stores their values, and enters an empty `if` body if they differ. The public macros forward `nil`, the expressions, Objective-C stringized expression names, and variadic arguments to the primitive forms.

## Dependencies
The header is guarded by a long include guard and assumes Objective-C/Clang extensions such as `@` string literals, `nil`, statement expressions, and `__typeof__`.

## Integration Points
It is intended as an `Inputs/assert` header for Objective-C checker tests that need XCTest-like assertion call sites and macro bodies.

## Risks
Because the macros evaluate arguments into temporaries, checker tests can observe expansion-side effects and expression types. Changes could alter whether diagnostics occur in macro expansions or user call sites.

## Test/Build Signals
The header has no RUN lines. Its signal comes through dependent Objective-C tests that include it and expect clang-tidy behavior around XCTest assertion macros.
