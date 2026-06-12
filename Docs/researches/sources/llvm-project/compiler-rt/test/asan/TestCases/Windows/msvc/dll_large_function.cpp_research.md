# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/dll_large_function.cpp

## Purpose
Make sure we can link a DLL with large functions which would mean functions such as __asan_loadN and __asan_storeN will be called from the DLL. We simulate the large function with -mllvm -asan-instrumentation-with-call-threshold=0.

## Important APIs/Data Structures
Primary local definitions: `f`. Important runtime/library calls and hooks: `__asan`.

## Control Flow
Execution enters `f`.

## Dependencies
lit dependencies include `%clang_cl_asan`, `lld-link`. requires `lld-available`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. REQUIRES gates: `lld-available`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %s -c -Fo%t.obj -mllvm -asan-instrumentation-with-call-threshold=0`
