# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/multiple_sigaltstack.cpp

## Purpose
This POSIX AddressSanitizer test exercises `multiple_sigaltstack.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `munmap`, `signal`, `sigaltstack`.

## Control Flow
Execution enters `main`. Signal or non-local-control-flow handling is part of the exercised path.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<signal.h>`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, stack poisoning/unpoisoning and unwinding, virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive.

## Test/Build Signals
1 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan %s -o %t && %env_asan_opts=use_sigaltstack=1 %run %t`
