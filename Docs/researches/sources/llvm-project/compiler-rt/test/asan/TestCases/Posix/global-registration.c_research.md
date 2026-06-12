# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/global-registration.c

## Purpose
Test that globals from different shared objects all get registered. This source file is compiled into three different source object files. Each object file declares a global buffer.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `dlopen`, `dlsym`, `strlen`, `fprintf`, `sprintf`. Compile-time roles or feature flags: `MAIN_FILE`, `SECONDARY_FILE`, `SHARED_LIBRARY_FILE`.

## Control Flow
Conditional compilation switches roles through `MAIN_FILE`, `SECONDARY_FILE`, `SHARED_LIBRARY_FILE`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. lit dependencies include `%clang_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with Windows heap/Rtl allocator interception, shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
7 RUN directive(s) compile or execute the test. FileCheck patterns assert `{{0x.* is located 1 bytes .* 'buffer1'}}`, `{{0x.* is located 1 bytes .* 'buffer2'}}`, `{{0x.* is located 1 bytes .* 'buffer3'}}`.

## Source Evidence
- RUN directives: 7; first directive: `%clang_asan -c -o %t-one.o -DMAIN_FILE %s`
- Representative checks: `{{0x.* is located 1 bytes .* 'buffer1'}}`, `{{0x.* is located 1 bytes .* 'buffer2'}}`, `{{0x.* is located 1 bytes .* 'buffer3'}}`
