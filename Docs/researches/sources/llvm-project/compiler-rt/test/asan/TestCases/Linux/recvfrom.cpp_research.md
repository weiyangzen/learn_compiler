# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/recvfrom.cpp

## Purpose
Test that ASan detects buffer overflow on read from socket via recvfrom. This will try to fast unwind on Arm Thumb, where fast unwinding does not work.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `read`, `recvfrom`, `sendto`, `memset`, `fprintf`. Compile-time roles or feature flags: `SENDTO`, `RECVFROM`.

## Control Flow
Conditional compilation switches roles through `SENDTO`, `RECVFROM`. Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<unistd.h>`, `<stdlib.h>`, `<string.h>`, `<netdb.h>`, `<sys/types.h>`, `<sys/socket.h>`, `<pthread.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `android, !fast-unwinder-works`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, threading and TLS state, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `{{READ of size 10 at 0x.* thread T1}}`, `{{    #1 0x.* in client_thread_udp.*recvfrom.cpp:}}[[@LINE-3]]`, `{{WRITE of size 10 at 0x.* thread T0}}`, `{{    #1 0x.* in main.*recvfrom.cpp:}}[[@LINE-2]]`. UNSUPPORTED gates: `android, !fast-unwinder-works`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan %s -DRECVFROM -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-RECVFROM`
- Representative checks: `{{READ of size 10 at 0x.* thread T1}}`, `{{    #1 0x.* in client_thread_udp.*recvfrom.cpp:}}[[@LINE-3]]`, `{{WRITE of size 10 at 0x.* thread T0}}`, `{{    #1 0x.* in main.*recvfrom.cpp:}}[[@LINE-2]]`, `{{Address 0x.* is located in stack of thread T0 at offset}}`
