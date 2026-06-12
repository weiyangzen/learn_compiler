# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/PropertyDeclarationCheck.cpp

## Purpose
Enforces Objective-C property naming consistent with lowerCamelCase and category prefix guidance.

## Important APIs/Data Structures
Uses `NamingStyle`, regex helpers for valid property names and category prefixes, and `generateFixItHint` for simple capitalization fixes.

## Control Flow
Matcher finds property declarations not matching the accepted regex. `check` distinguishes category properties and class extensions, validates prefixes, diagnoses, and emits simple rename fix-its when possible.

## Dependencies
Depends on Objective-C AST matchers and LLVM Regex.

## Integration Points
Registered as `objc-property-declaration`.

## Risks
Regex-based naming can permit unusual capitalization to avoid false positives; fix-its handle only CamelCase/prefixed CamelCase cases.

## Test/Build Signals
Tests should cover standard properties, category prefixes, class extensions, acronyms, invalid prefix case, and no-fix snake_case cases.
