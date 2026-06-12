# Research: sources/llvm-project/libcxx/test/libcxx/containers/sequences/vector/asan_turning_off.pass.cpp

## Purpose
Checks AddressSanitizer annotations and poisoning behavior for libc++ vector storage.

## Important APIs/Data Structures
Includes: `assert.h`, `stdlib.h`, `vector`, `new`. Primary API/member references: `at`, `end`, `back`, `size`, `push_back`, `value`. Local functions: `main`. Local helper types: `reuse_allocator`, `user_allocator`, `std`.

## Control Flow
The runtime path mutates container size/capacity, checks ASan poisoning with helper predicates or allocation reuse, and exits only after the annotation state matches the expected storage boundary.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Lit constraints/directives: `UNSUPPORTED: c++03`.

## Integration Points
This report maps to a libc++ test-suite entry for `std::vector`. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
ASan poisoning behavior may depend on sanitizer availability and allocation reuse details.

## Test/Build Signals
Test mode: runtime pass. Expected signals include `assert(`. Lit directives present: `UNSUPPORTED: c++03`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
