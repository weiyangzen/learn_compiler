# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_intercept_memchr.cpp

## Purpose
On windows 64-bit, the memchr function is written in assembly and is not hookable with the interception library. There is not enough padding before the function and there is a short jump on the second instruction which doesn't not allow enough space to encode a 64-bit indirect jump.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `memchr`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_function`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<string.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. unsupported configurations are `x86_64-windows`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan/libc interceptor dispatch, shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`. UNSUPPORTED gates: `x86_64-windows`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `AddressSanitizer: stack-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`, `READ of size 7 at [[ADDR]] thread T0`, `memchr`, `memchr`, `test_function {{.*}}dll_intercept_memchr.cpp:[[@LINE-5]]`
