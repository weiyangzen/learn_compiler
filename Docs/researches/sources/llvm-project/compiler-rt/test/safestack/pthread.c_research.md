# Research: sources/llvm-project/compiler-rt/test/safestack/pthread.c

## Purpose
This file is a SafeStack test/configuration unit for `pthread`. Its own leading comment states: Test that pthreads receive their own unsafe stack.

## Important APIs/Data Structures
The file includes `<stdlib.h>`, `<string.h>`, `<pthread.h>`, `"utils.h"`; defines functions `t1_start`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `t1_start` shaping setup or callbacks. The primary lit command is `%clang_safestack %s -pthread -o %t`

## Dependencies
header dependencies: `<stdlib.h>`, `<string.h>`, `<pthread.h>`, `"utils.h"`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack %s -pthread -o %t`, `%run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive

## Test/Build Signals
RUN directives: 2; first is `%clang_safestack %s -pthread -o %t`
