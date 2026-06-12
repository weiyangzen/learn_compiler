# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/dll_and_lib.cpp

## Purpose
Just make sure we can link an implib into another DLL This used to fail between r212699 and r212814.

## Important APIs/Data Structures
Primary local definitions: `f1`, `f2`. Compile-time roles or feature flags: `CONFIG`.

## Control Flow
Conditional compilation switches roles through `CONFIG`. Execution enters `f1`, `f2`.

## Dependencies
lit dependencies include `%clang_cl_asan`, `lld-link`. requires `lld-available`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. REQUIRES gates: `lld-available`.

## Source Evidence
- RUN directives: 4; first directive: `%clang_cl_asan -DCONFIG=1 %s -c -Fo%t.1.obj`
