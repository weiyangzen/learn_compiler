# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/stack-trace-dlclose.cpp

## Purpose
This Linux AddressSanitizer test exercises `stack-trace-dlclose.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `dlopen`, `dlclose`, `dlsym`, `__interceptor`. Compile-time roles or feature flags: `SHARED`, `SO_DIR`.

## Control Flow
Conditional compilation switches roles through `SHARED`, `SO_DIR`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `double-free`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<dlfcn.h>`, `<stdlib.h>`, `<stdio.h>`, `<unistd.h>`, `<sanitizer/common_interface_defs.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `{{    #0 0x.* in (__interceptor_)?malloc}}`, `{{    #1 0x.* \(<unknown module>\)}}`, `{{    #2 0x.* in main}}`. REQUIRES gates: `stable-runtime`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 5; first directive: `rm -rf %t-dir`
- Representative checks: `{{    #0 0x.* in (__interceptor_)?malloc}}`, `{{    #1 0x.* \(<unknown module>\)}}`, `{{    #2 0x.* in main}}`
