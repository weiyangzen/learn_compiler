# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/preinit_test.cpp

## Purpose
GNU driver doesn't handle .so files properly. This test ensures that we call __asan_init early enough. We build a shared library w/o asan instrumentation and the binary with asan instrumentation.

## Important APIs/Data Structures
Primary local definitions: `get`, `FUNC`, `A`. Important runtime/library calls and hooks: `__asan`. Compile-time roles or feature flags: `FUNC`.

## Control Flow
Conditional compilation switches roles through `FUNC`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `get`, `FUNC`, `A`.

## Dependencies
lit dependencies include `%clangxx`, `%clangxx_asan`, `%run`. requires `Clang`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with shared library and dynamic loader integration, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. REQUIRES gates: `Clang`.

## Source Evidence
- RUN directives: 4; first directive: `mkdir -p %t.dir && cd %t.dir`
