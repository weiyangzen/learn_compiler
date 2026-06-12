# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/dll_control_c.cpp

## Purpose
RUNX: %run %t %t.dll 2>&1 | FileCheck %s Check that ASan does not CHECK fail when SEH is used around a crash from a thread injected by control C.

## Important APIs/Data Structures
Primary local definitions: `__declspec`, `DllMain`, `run_child`, `ignore_control_c`, `run_parent`. Important runtime/library calls and hooks: `new`, `WaitForSingleObject`, `memset`, `printf`.

## Control Flow
Execution enters `__declspec`, `DllMain`, `run_child`, `ignore_control_c`, `run_parent`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `in DllMain DLL_PROCESS_DETACH`, `CrashOnProcessDetach`, `caught crash`, `child quit with STATUS_CONTROL_C_EXIT`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan -Od %p/../dll_host.cpp -Fe%t`
- Representative checks: `in DllMain DLL_PROCESS_DETACH`, `CrashOnProcessDetach`, `caught crash`, `child quit with STATUS_CONTROL_C_EXIT`
