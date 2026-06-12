# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/longjmp_chk.c

## Purpose
Verify that use of longjmp() in a _FORTIFY_SOURCE'd library (without ASAN) is correctly intercepted such that the stack is unpoisoned. Note: it is essential that the external library is not built with ASAN, otherwise it would be able to unpoison the stack before use.

## Important APIs/Data Structures
Primary local definitions: `external_callme`, `external_longjmp`, `external_check_stack`, `callback`, `main`. Important runtime/library calls and hooks: `longjmp`, `setjmp`, `__asan`, `__asan_address_is_poisoned`. Compile-time roles or feature flags: `IS_LIBRARY`, `_FORTIFY_SOURCE`.

## Control Flow
Conditional compilation switches roles through `IS_LIBRARY`, `_FORTIFY_SOURCE`. Execution enters `external_callme`, `external_longjmp`, `external_check_stack`, `callback`, `main`. Signal or non-local-control-flow handling is part of the exercised path.

## Dependencies
C/C++ dependencies include `<setjmp.h>`, `<assert.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clang`, `%clang_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive.

## Test/Build Signals
3 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 3; first directive: `%clang -DIS_LIBRARY -D_FORTIFY_SOURCE=2 -O2 %s -c -o %t.o`
