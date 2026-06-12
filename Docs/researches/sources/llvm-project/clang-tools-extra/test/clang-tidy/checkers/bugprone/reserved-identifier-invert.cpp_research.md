# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/reserved-identifier-invert.cpp

## Purpose
This C++ test exercises `bugprone-reserved-identifier` in inverted mode, where implementation-like headers are expected to use reserved identifiers unless allowlisted.

## Important APIs and Data Structures
Important options are `Invert: true` and `AllowedIdentifiers` for standard-library names such as `std`, `reference_wrapper`, `ref`, `cref`, `type`, and `get`. The file defines `std`-namespace declarations, helper classes, templates, and function parameters.

## Control Flow
The test warns on unreserved names like `f`, `helper`, `Helper`, `_helper2`, template parameter `Up`, and parameter `u`, while allowing names matching the allowlist or already-reserved forms. Fixes add appropriate leading underscores.

## Dependencies
It depends on include paths for reserved-identifier inputs and system headers, plus clang-tidy option parsing.

## Integration Points
It integrates the checker with implementation-header style enforcement and allowlist regex handling.

## Risks
Risks include over-warning on allowlisted public API names or generating invalid replacement names for template parameters and function signatures.

## Test/Build Signals
Signals are diagnostics under inverted semantics and fixes such as `__f`, `__helper`, `_Helper`, `_Up`, and `__u` where expected.
