# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/fuse-lld-globals.cpp

## Purpose
This Windows AddressSanitizer test exercises `fuse-lld-globals.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `memset`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `lld-available`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with threading and TLS state, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `{{READ of size 1 at 0x.* thread T0}}`, `{{    #0 0x.* in main .*fuse-lld-globals.cpp:}}[[@LINE-2]]`, `{{0x.* is located 0 bytes after global variable}}`, `{{.*YYY.* of size 10}}`. REQUIRES gates: `lld-available`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -fuse-ld=lld -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `{{READ of size 1 at 0x.* thread T0}}`, `{{    #0 0x.* in main .*fuse-lld-globals.cpp:}}[[@LINE-2]]`, `{{0x.* is located 0 bytes after global variable}}`, `{{.*YYY.* of size 10}}`
