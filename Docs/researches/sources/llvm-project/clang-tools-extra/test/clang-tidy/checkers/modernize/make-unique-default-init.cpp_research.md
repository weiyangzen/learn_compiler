# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique-default-init.cpp

## Purpose
This test verifies `modernize-make-unique` handling of default initialization when `IgnoreDefaultInitialization` is configured as `false`.

## Important APIs/Data Structures
- RUN uses C++14-or-later and sets `modernize-make-unique.IgnoreDefaultInitialization: 'false'`.
- Includes `<memory>` and `<vector>`.
- Patterns distinguish `new T`, `new T()`, arrays, and vector-like cases where default initialization semantics matter.

## Control Flow
The check processes unique pointer construction/reset patterns and decides whether default-initialized allocations should be rewritten. With the option disabled, it is allowed to produce fixes for cases that might otherwise be ignored.

## Dependencies
The test uses standard smart pointer declarations from `<memory>` and clang-tidy option parsing. It is otherwise self-contained.

## Integration Points
This integrates make-unique with initialization-kind analysis and the `IgnoreDefaultInitialization` option.

## Risks
The main risk is changing value-initialization versus default-initialization semantics, especially for scalar types and arrays. The option under test controls that tradeoff explicitly.

## Test/Build Signals
The C++14-or-later RUN must produce warnings/fixes according to the configured default-initialization policy.
