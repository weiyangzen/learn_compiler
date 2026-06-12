# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedReturnValueCheck.cpp

## Purpose
Implements warnings for discarded return values from configured functions or functions returning configured error-like types.

## Important APIs/data structures
Defines matcher `isInstantiatedFrom`, assignment-operator exclusion, default `CheckedFunctions`, default `CheckedReturnTypes`, option `AllowCastToVoid`, and protected constructors for derived checks.

## Control flow
`registerMatchers()` builds call matchers excluding void and assignment operators, optionally treats casts to void as suppression, then matches discarded calls in compound, if, loop, range-for, and switch-case contexts. `check()` reports the call and optionally notes that a void cast silences the warning.

## Dependencies
Uses AST matchers, tidy regex utilities, option utilities, operator kind constants, and source traversal policy from the header.

## Integration points
The CERT module registers this class as `cert-err33-c` and overrides `CheckedFunctions` plus `AllowCastToVoid`.

## Risks
Discarded-value context recognition is syntactic and explicitly avoids GNU statement expressions; regex lists are broad and require careful maintenance.

## Test/build signals
Tests should cover default functions, return-type matching, templates, casts to void with both option states, assignment operators, control-statement bodies, and CERT option overrides.
