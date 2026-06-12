# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/DeallocInCategoryCheck.cpp

## Purpose
Warns when Objective-C category implementations define `-dealloc`.

## Important APIs/Data Structures
Uses an `objcMethodDecl` matcher for instance method `dealloc` with `objcCategoryImplDecl` context.

## Control Flow
The check binds both the method and category implementation, then diagnoses at the method location with the category name.

## Dependencies
Depends on Objective-C declarations and AST matchers.

## Integration Points
Registered as `objc-dealloc-in-category`.

## Risks
May warn for classes where `dealloc` is not semantically special, but comments consider that unlikely.

## Test/Build Signals
Tests should cover category implementations, class implementations, class methods, and non-dealloc methods.
