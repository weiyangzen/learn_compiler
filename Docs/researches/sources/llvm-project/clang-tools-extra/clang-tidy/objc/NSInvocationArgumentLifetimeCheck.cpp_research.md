# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/NSInvocationArgumentLifetimeCheck.cpp

## Purpose
Warns under ARC when `NSInvocation` argument/return APIs receive pointers to Objective-C object or block variables with managed ownership instead of `__unsafe_unretained`.

## Important APIs/Data Structures
Defines polymorphic matcher `isObjCManagedLifetime`, ownership text constants, and fix-it helpers for local variable declarations.

## Control Flow
Matcher finds `getArgument:atIndex:`/`getReturnValue:` calls on `NSInvocation *` whose first argument descends to managed object/block references. `check` diagnoses and may replace/insert ownership qualifiers on local variables.

## Dependencies
Depends on Objective-C ARC type qualifiers, AST matchers, lexer source ranges, and source-manager APIs.

## Integration Points
Registered as `objc-nsinvocation-argument-lifetime` and gated to ObjC ARC in the header.

## Risks
Fix-its rely on textual search for `__weak`/`__strong`; parameters and ivar references intentionally avoid automated fixes.

## Test/Build Signals
Tests should cover weak, strong, implicit strong, unsafe-unretained, ivars, fields, parameters, macros, and both NSInvocation selectors.
