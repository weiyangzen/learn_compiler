# Research: sources/llvm-project/compiler-rt/test/safestack/pthread-stack-size.c

## Purpose
This file is a SafeStack test/configuration unit for `pthread stack size`. Its own leading comment states: Test unsafe stack deallocation with custom stack sizes, in particular ensure that we correctly deallocate small stacks and don't accidentally deallocate adjacent memory.

## Important APIs/Data Structures
The file includes `<pthread.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`; defines functions `wait_until`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `wait_until` shaping setup or callbacks. The primary lit command is `%clang_safestack %s -pthread -o %t`

## Dependencies
header dependencies: `<pthread.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack %s -pthread -o %t`, `%run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive

## Test/Build Signals
RUN directives: 2; first is `%clang_safestack %s -pthread -o %t`
