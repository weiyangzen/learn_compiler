# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/swapcontext_annotation.cpp

## Purpose
Check that ASan plays well with annotated makecontext/swapcontext. This test is too subtle to try on non-x86 arch for now. Android and musl do not support swapcontext.

## Important APIs/Data Structures
Primary local definitions: `LongJump`, `CallNoReturn`, `NextChild`, `Child`, `Run`, `ChildHugeStack`, `DoRunHugeStack`, `RunHugeStack`, `handler`, `main`. Important runtime/library calls and hooks: `new`, `delete`, `signal`, `sigaction`, `longjmp`, `setjmp`, `printf`, `__asan`, `__sanitizer`.

## Control Flow
Execution enters `LongJump`, `CallNoReturn`, `NextChild`, `Child`, `Run`, and 5 more. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. Signal or non-local-control-flow handling is part of the exercised path. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<setjmp.h>`, `<signal.h>`, `<stdio.h>`, `<sys/time.h>`, `<ucontext.h>`, `<unistd.h>`, `<sanitizer/common_interface_defs.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `x86-target-arch && glibc-2.27`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with threading and TLS state, signal/exception handling, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive.

## Test/Build Signals
9 RUN directive(s) compile or execute the test. FileCheck patterns assert `WARNING: ASan doesn't fully support makecontext/swapcontext`, `ASan is ignoring requested __asan_handle_no_return`, `ASan is ignoring requested __asan_handle_no_return`, `Child stack: [[CHILD_STACK:0x[0-9a-f]*]]`. REQUIRES gates: `x86-target-arch && glibc-2.27`.

## Source Evidence
- RUN directives: 9; first directive: `%clangxx_asan -std=c++11 -lpthread -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Representative checks: `WARNING: ASan doesn't fully support makecontext/swapcontext`, `ASan is ignoring requested __asan_handle_no_return`, `ASan is ignoring requested __asan_handle_no_return`, `Child stack: [[CHILD_STACK:0x[0-9a-f]*]]`, `Main context from: [[CHILD_STACK]] 524288`
