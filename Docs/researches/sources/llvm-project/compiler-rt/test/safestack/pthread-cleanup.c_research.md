# Research: sources/llvm-project/compiler-rt/test/safestack/pthread-cleanup.c

## Purpose
This file is a SafeStack test/configuration unit for `pthread cleanup`. Its own leading comment states: Test unsafe stack deallocation. Unsafe stacks are not deallocated immediately at thread exit. They are deallocated by following exiting threads.

## Important APIs/Data Structures
The file includes `<stdlib.h>`, `<string.h>`, `<pthread.h>`; defines functions `start`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `start` shaping setup or callbacks. The primary lit command is `%clang_safestack %s -pthread -o %t`

## Dependencies
header dependencies: `<stdlib.h>`, `<string.h>`, `<pthread.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack %s -pthread -o %t`, `%run %t 0`, `not --crash %run %t 1`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive

## Test/Build Signals
RUN directives: 3; first is `%clang_safestack %s -pthread -o %t`
