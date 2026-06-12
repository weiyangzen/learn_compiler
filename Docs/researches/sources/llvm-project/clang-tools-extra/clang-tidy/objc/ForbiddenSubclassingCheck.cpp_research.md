# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/ForbiddenSubclassingCheck.cpp

## Purpose
Warns when Objective-C interfaces subclass framework classes known or configured as not intended for subclassing.

## Important APIs/Data Structures
Stores `ForbiddenSuperClassNames`, parsed from `ClassNames` with a default semicolon list. Matcher binds subclass and forbidden superclass.

## Control Flow
Construction parses options; matcher finds interfaces derived from any forbidden class; `check` emits a diagnostic naming both classes.

## Dependencies
Depends on options utilities and Objective-C AST matchers.

## Integration Points
Registered as `objc-forbidden-subclassing`; options are serialized for configuration.

## Risks
The stored option key is `ForbiddenSuperClassNames` while construction reads `ClassNames`, which is a compatibility/configuration detail to watch.

## Test/Build Signals
Tests should cover default forbidden classes, configured classes, indirect derivation, and ObjC language gating.
