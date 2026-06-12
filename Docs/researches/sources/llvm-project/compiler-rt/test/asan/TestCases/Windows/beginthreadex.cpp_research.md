# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/beginthreadex.cpp

## Purpose
This Windows AddressSanitizer test exercises `beginthreadex.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `thread_proc`, `main`. Important runtime/library calls and hooks: `WaitForSingleObject`, `_beginthreadex`.

## Control Flow
Execution enters `thread_proc`, `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<windows.h>`, `<process.h>`. lit dependencies include `%clang_cl_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with threading and TLS state, signal/exception handling, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
2 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
