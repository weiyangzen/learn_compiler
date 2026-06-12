# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/AssertEqualsCheck.cpp

## Purpose
Warns when XCTest equality macros compare `NSString *` objects with scalar equality macros instead of object equality macros.

## Important APIs/Data Structures
Uses a `StringMap` from `XCTAssertEqual`/`XCTAssertNotEqual` to object-aware macro names and binds binary operators expanded from those macros.

## Control Flow
Matchers find `==`/`!=` inside macro expansions with an `NSString *` operand; `check` walks two macro caller levels and replaces the macro name at the call site.

## Dependencies
Depends on Objective-C language mode, clang AST matchers, macro source-manager APIs, and LLVM `StringMap`.

## Integration Points
Registered by `ObjCTidyModule` as `objc-assert-equals`.

## Risks
Macro nesting assumptions are fragile if XCTest macro implementation changes; type matching is specific to canonical `NSString *`.

## Test/Build Signals
Tests should cover both macros, NSString on either side, non-string operands, and fix-it call-site replacement.
