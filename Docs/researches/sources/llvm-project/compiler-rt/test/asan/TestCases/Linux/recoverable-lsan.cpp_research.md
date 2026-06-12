# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/recoverable-lsan.cpp

## Purpose
Ensure that output is the same but exit code depends on halt_on_error value

## Important APIs/Data Structures
Primary local definitions: `f`, `main`. Important runtime/library calls and hooks: `malloc`.

## Control Flow
Execution enters `f`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `memory leaks`, `LeakSanitizer`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `leak-detection`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with LeakSanitizer behavior under ASan, allocation/deallocation diagnostics, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `memory leaks`, `LeakSanitizer`. REQUIRES gates: `leak-detection`. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan %s -o %t`
- Representative checks: `LeakSanitizer: detected memory leaks`
