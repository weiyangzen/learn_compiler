# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_allocator_testlib.cpp

## Purpose
`sanitizer_allocator_testlib.cpp` implements a malloc replacement shared library based on `CombinedAllocator` for end-to-end allocator integration testing.

## Important APIs/Data Structures
It defines allocator params `__AP64`, typedefs `PrimaryAllocator`, `Allocator`, and `AllocatorCache`, thread-local cache state, `thread_dtor()`, `thread_init()`, and exported allocation functions `malloc`, `free`, `calloc`, `realloc`, `memalign`, `posix_memalign`, `valloc`, aliases for `cfree`, `pvalloc`, `__libc_memalign`, and C++ new/delete operators.

## Control Flow
The first allocation on a thread lazily initializes global allocator state and a pthread key, initializes the thread cache, then allocation APIs delegate to `CombinedAllocator`. The pthread destructor cycles until the final pass, then swallows the thread cache. An `AtExit` object prints allocator stats and RSS.

## Dependencies
It depends on sanitizer allocator/common headers, POSIX pthreads, libc file and memory routines, optional sanitizer malloc/free hooks, and platform interceptor feature macros.

## Integration Points
The file can be built as a preloadable shared library to run external applications against sanitizer_common's allocator implementation.

## Risks
Global initialization is guarded by a plain boolean and assumes benign early-thread behavior. `calloc` multiplies without overflow checks. The test library is Linux/POSIX-oriented and has hard-coded allocator space sizing. Stubbed `malloc_usable_size`, `mallinfo`, and `mallopt` do not implement full libc semantics.

## Test/Build Signals
Build signal is successful shared-library compilation with sanitizer_common sources. Runtime signals include successful `LD_PRELOAD` use, allocator stats at exit, RSS reporting, thread cache cleanup, and applications running without allocator crashes.
