# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/SuperSelfCheck.cpp

## Purpose
Warns on `[super self]` inside NSObject-derived initializers and suggests `[super init]`.

## Important APIs/Data Structures
Defines custom matchers for initializer methods, implementation interfaces, and super-instance message receivers.

## Control Flow
Matcher finds selector `self` sent to `super` inside initializer methods of NSObject-derived implementations; `check` diagnoses and replaces the full message expression when source locations are safe.

## Dependencies
Depends on Objective-C AST matchers and source locations.

## Integration Points
Registered as `objc-super-self`.

## Risks
The fix assumes `[super init]` is the intended initializer, which may be too specific for designated initializer patterns.

## Test/Build Signals
Tests should cover init methods, non-init methods, non-NSObject classes, macro locations, and fix-it replacement.
