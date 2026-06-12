# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/AvoidNSErrorInitCheck.cpp

## Purpose
Warns on direct `-[NSError init]`, which does not create a useful NSError object.

## Important APIs/Data Structures
Uses an `objcMessageExpr` matcher with selector `init` and receiver type `NSError *`.

## Control Flow
Matcher binds `nserrorInit`; `check` emits a diagnostic recommending domain/code/userInfo constructors.

## Dependencies
Depends on Objective-C AST matchers.

## Integration Points
Registered as `objc-avoid-nserror-init`.

## Risks
No fix-it is provided because the correct domain/code/userInfo values are context-specific.

## Test/Build Signals
Tests should cover `[NSError init]`, subclass/typed receivers if relevant, and non-NSError init calls.
