# Research: sources/llvm-project/libcxx/test/libcxx/containers/unord/non_const_comparator.verify.cpp

## Purpose
Diagnostic test requiring unordered containers to warn when hash/equality functors are not const-callable.

## Important APIs/Data Structures
Includes: `__type_traits/invoke.h`, `unordered_set`, `unordered_map`. Primary API/member references: `at`, `size`. Local functions: `f`. Local helper types: `BadHash`, `BadEqual`.

## Control Flow
The test is compiled by libc++ lit in verify mode. It instantiates the targeted templates, intentionally triggers or suppresses diagnostics, and FileCheck-style comments (``expected-warning`, `assert(`, `static_assert``) define the expected compiler outcome.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Lit constraints/directives: `UNSUPPORTED: c++03`, `REQUIRES: diagnose-if-support`.

## Integration Points
This report maps to a libc++ test-suite entry for libc++ `__hash_table` unordered-container internals. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Expected-warning/error line counts can drift when overload sets or diagnostic wording changes.

## Test/Build Signals
Test mode: verify compile. Expected signals include `expected-warning`, `assert(`, `static_assert`. Lit directives present: `UNSUPPORTED: c++03`, `REQUIRES: diagnose-if-support`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
