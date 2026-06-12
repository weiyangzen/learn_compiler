# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_report_globals_symbolization_at_startup.cpp

## Purpose
initialization failure.

## Important APIs/Data Structures
Primary local definitions: `main`, `foo_from_dll`, `DllMain`. Important runtime/library calls and hooks: `printf`. Compile-time roles or feature flags: `EXE`, `DLL`.

## Control Flow
Conditional compilation switches roles through `EXE`, `DLL`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`, `foo_from_dll`, `DllMain`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<windows.h>`, `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. requires `asan-dynamic-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, FORTIFY and printf-family interception, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `in DLL(reason=1)`, `hello!`, `in DLL(reason=0)`. REQUIRES gates: `asan-dynamic-runtime`.

## Source Evidence
- RUN directives: 4; first directive: `%clang_cl_asan %LD %Od -DDLL %s %Fe%t.dll \`
- Representative checks: `in DLL(reason=1)`, `hello!`, `in DLL(reason=0)`
