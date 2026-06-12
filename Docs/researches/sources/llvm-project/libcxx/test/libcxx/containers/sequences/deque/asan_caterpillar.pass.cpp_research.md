# Research: sources/llvm-project/libcxx/test/libcxx/containers/sequences/deque/asan_caterpillar.pass.cpp

## Purpose
Checks AddressSanitizer annotations and poisoning behavior for libc++ deque storage.

## Important APIs/Data Structures
Includes: `deque`, `cstdio`, `check_assertion.h`. Primary API/member references: `insert`, `erase`, `at`, `begin`, `end`, `back`. Local functions: `test1`, `test2`, `main`.

## Control Flow
The runtime path mutates container size/capacity, checks ASan poisoning with helper predicates or allocation reuse, and exits only after the annotation state matches the expected storage boundary.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Assertion checks depend on libc++ test support (`check_assertion.h`/assert macros) and usually Unix-style abort interception. Lit constraints/directives: `REQUIRES: has-unix-headers`, `UNSUPPORTED: c++03, no-localization`.

## Integration Points
This report maps to a libc++ test-suite entry for `std::deque`. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
ASan poisoning behavior may depend on sanitizer availability and allocation reuse details.

## Test/Build Signals
Test mode: runtime pass. Expected signals include none observed. Lit directives present: `REQUIRES: has-unix-headers`, `UNSUPPORTED: c++03, no-localization`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
