# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/wrappers_cpp_test.cpp

## Purpose
This file tests Scudo's C++ allocation wrappers: scalar and array `new`/`delete`, nothrow forms, sized delete operators, mismatch death checks, hooks, threaded allocation, and allocation after fork while other threads allocate.

## Important APIs/Data Structures
The file declares sized `operator delete` and `operator delete[]`, optional hook contexts `AllocContext` and `DeallocContext`, fixture `ScudoWrappersCppTest`, helper `testCxxNew<T>`, and a small `Pixel` class. Hook verification uses optional `__scudo_allocate_hook` and `__scudo_deallocate_hook`.

## Control Flow
`New` runs `testCxxNew` across primitive types and `Pixel`, unless mismatch tests are skipped by environment or Android. The helper allocates scalar and array objects, verifies hooks and sizes, writes memory, checks wrong delete form death, uses sized delete directly, and checks double-delete death. `ThreadedNew` starts 32 threads that wait on a condition variable, allocate random-sized arrays, write them, and delete all pointers. `AllocAfterFork` runs allocator churn in background threads and repeatedly forks children that allocate/write/free before exiting, with a Linux max-map-count guard.

## Dependencies
The file includes `memtag.h`, the unit test shim, and C++ atomic, condition variable, file stream, memory, mutex, thread, and vector headers. Mismatch testing is disabled on Android; fork coverage is skipped on Fuchsia.

## Integration Points
C++ wrappers sit on top of Scudo's combined allocator and mismatch-check options. The tests validate public C++ ABI behavior, hook integration, thread safety, memory-tag interaction workaround in joins, and fork safety under concurrent allocator activity.

## Risks
Mismatch death behavior depends on platform support and default options. Fork stress can be flaky under low `vm.max_map_count`, so the test self-skips in that condition. Threaded tests use random sizes and scheduling, making failures useful but sometimes hard to reproduce.

## Test/Build Signals
Passing tests confirm C++ allocation/deallocation forms, sized delete hooks, mismatch detection, threaded allocation stability, and post-fork allocation behavior. Hook checks only assert when hook tests are compiled in.
