# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/textdomain.c

## Purpose
Android NDK does not have libintl.h

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `textdomain`.

## Control Flow
Execution enters `main`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`, `<libintl.h>`. lit dependencies include `%clang_asan`, `%run`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_asan -O0 -g %s -o %t`
