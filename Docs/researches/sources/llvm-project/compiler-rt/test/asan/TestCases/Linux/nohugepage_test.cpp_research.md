# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/nohugepage_test.cpp

## Purpose
Regression test for where asan consumed too much RAM due to transparent hugetables. Would be great to run the test with no_huge_pages_for_shadow=0, but the result will depend on the OS version and settings... WARNING: this test is very subtle and may nto work on some systems.

## Important APIs/Data Structures
Primary local definitions: `FileToString`, `ReadShadowRss`, `TouchNoAsan`, `main`. Important runtime/library calls and hooks: `mmap`, `read`, `fprintf`, `__asan`, `__asan_poison_memory_region`.

## Control Flow
Execution enters `FileToString`, `ReadShadowRss`, `TouchNoAsan`, `main`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/mman.h>`, `<sys/types.h>`, `<sys/stat.h>`, `<fcntl.h>`, `<unistd.h>`, `<errno.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `x86_64-target-arch, shadow-scale-3`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, virtual memory and shadow mapping, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `RSS CHANGE IS 2 => 3: SMALL`, `RSS CHANGE IS 3 => 4: LARGE`. REQUIRES gates: `x86_64-target-arch, shadow-scale-3`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -g %s -o %t`
- Representative checks: `RSS CHANGE IS 2 => 3: SMALL`, `RSS CHANGE IS 3 => 4: LARGE`
