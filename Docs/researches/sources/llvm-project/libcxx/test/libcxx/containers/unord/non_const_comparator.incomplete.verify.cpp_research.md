# Research: sources/llvm-project/libcxx/test/libcxx/containers/unord/non_const_comparator.incomplete.verify.cpp

## Purpose
Negative-space verify test ensuring unordered containers do not diagnose non-const comparator/hasher viability before incomplete key types are complete.

## Important APIs/Data Structures
Includes: `unordered_set`, `unordered_map`, `functional`, `test_macros.h`. Primary API/member references: `at`, `value`. Local functions: `test_set`, `test_map`, `f`. Local helper types: `Container`.

## Control Flow
The test is compiled by libc++ lit in verify mode. It instantiates the targeted templates, intentionally triggers or suppresses diagnostics, and FileCheck-style comments (``expected-no-diagnostics``) define the expected compiler outcome.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Lit constraints/directives: `UNSUPPORTED: c++03`.

## Integration Points
This report maps to a libc++ test-suite entry for libc++ `__hash_table` unordered-container internals. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Expected-warning/error line counts can drift when overload sets or diagnostic wording changes.

## Test/Build Signals
Test mode: verify compile. Expected signals include `expected-no-diagnostics`. Lit directives present: `UNSUPPORTED: c++03`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
