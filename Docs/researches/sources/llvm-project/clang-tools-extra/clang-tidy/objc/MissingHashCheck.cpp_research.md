# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/MissingHashCheck.cpp

## Purpose
Warns when an NSObject-derived implementation defines `-isEqual:` without defining `-hash`.

## Important APIs/Data Structures
Defines custom matchers `hasInterface` and `hasInstanceMethod`; matches `isEqual:` methods in implementations directly derived from NSObject lacking `hash`.

## Control Flow
Matcher binds the implementation; `check` diagnoses at the implementation location.

## Dependencies
Depends on Objective-C AST declarations and matchers.

## Integration Points
Registered as `objc-missing-hash`.

## Risks
Only direct NSObject derivation is matched, so deeper inheritance may be missed depending on matcher semantics.

## Test/Build Signals
Tests should cover missing/present hash, non-NSObject classes, class extensions, and method spelling.
