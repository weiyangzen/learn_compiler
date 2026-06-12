# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/init-order-pthread-create.cpp

## Purpose
Check that init-order checking is properly disabled if pthread_create is called.

## Important APIs/Data Structures
Primary local definitions: `main`, `GlobalPollerStarter`. Important runtime/library calls and hooks: `pthread_create`, `pthread_attr_init`, `printf`, `glob`. Compile-time roles or feature flags: `CONFIG1`.

## Control Flow
Conditional compilation switches roles through `CONFIG1`. Execution enters `main`, `GlobalPollerStarter`. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<pthread.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
4 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -c -DCONFIG1 %s -o %t1.o`
