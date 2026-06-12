# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedReturnValueCheck.h

## Purpose
Declares the configurable unused-return-value check and constructors used by derived or alias checks.

## Important APIs/data structures
Stores checked function regexes, checked return type regexes, and `AllowCastToVoid`; overrides option storage, matcher registration, diagnostics, and traversal kind.

## Control flow
The public constructor reads default options, while protected constructors allow specialized check instances to provide lists directly.

## Dependencies
Depends on clang-tidy base APIs and `<string>`.

## Integration points
Included by the implementation and the listed CERT module for `cert-err33-c`.

## Risks
Protected constructor behavior must stay aligned with `storeOptions()` and `AllowCastToVoid` handling to avoid inconsistent aliases.

## Test/build signals
Build coverage includes CERT registration; tests should validate options and suppression notes.

## Additional scope note
The protected constructors are also significant for reuse: a module can supply a custom checked-function set without duplicating the matcher implementation, which is how policy aliases remain maintainable.
