# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_host.cpp

## Purpose
This is a host program for DLL tests. Just make sure we can compile this. The actual compile&run sequence is to be done by the DLL tests.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `LoadLibrary`, `FreeLibrary`, `GetProcAddress`, `printf`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`. unsupported configurations are `target={{.*-windows-gnu}}`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `target={{.*-windows-gnu}}`. XFAIL markers: `msvc`.

## Source Evidence
- RUN directives: 1; first directive: `%clang_cl_asan -Od %s -Fe%t`
