# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_thread_stack_array_left_oob.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_thread_stack_array_left_oob.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `thread_proc`, `test_function`. Important runtime/library calls and hooks: `malloc`, `CreateThread`, `WaitForSingleObject`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `thread_proc`, `test_function`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<windows.h>`, `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: stack-buffer-underflow on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 1 at [[ADDR]] thread T1`, `thread_proc{{.*}}dll_thread_stack_array_left_oob.cpp:[[@LINE-3]]`, `Address [[ADDR]] is located in stack of thread T1 at offset [[OFFSET:.*]] in frame`, `thread_proc{{.*}}dll_thread_stack_array_left_oob.cpp`
