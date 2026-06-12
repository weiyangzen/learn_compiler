# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/large_allocator_unpoisons_on_free.cpp

## Purpose
Test that LargeAllocator unpoisons memory before releasing it to the OS. The memory is released only when the deallocated chunk leaves the quarantine, otherwise the mmap(p, ...) call overwrites the malloc header.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `posix_memalign`, `mmap`, `munmap`, `memset`. Compile-time roles or feature flags: `__ANDROID__`.

## Control Flow
Conditional compilation switches roles through `__ANDROID__`. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<string.h>`, `<sys/mman.h>`, `<stdlib.h>`, `<unistd.h>`, `<malloc.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocator quarantine sizing, allocation/deallocation diagnostics, virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping.

## Test/Build Signals
2 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan %s -o %t`
