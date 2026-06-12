# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/standalone_malloc_test.cpp

## Purpose
This standalone stress test exercises the platform malloc implementation under many threads and deep call stacks.

## Important APIs/Data Structures
It uses pthreads, `malloc`, `free`, `malloc_usable_size` where available, STL vectors, and recursive `DeepStack<depth>` templates to force allocations from deep stack frames.

## Control Flow
Worker threads allocate and free blocks of varying sizes, optionally inspect usable sizes, and sort or retain allocation metadata. The exported `standalone_malloc_test` function runs threaded allocation stress and deep-stack allocation paths.

## Dependencies
The file depends on host libc malloc headers, pthreads, STL vector/algorithm, and stdio. It is not a normal GoogleTest source.

## Integration Points
This test can be linked into sanitizer test binaries or standalone harnesses to exercise allocator interception and stack collection under malloc-heavy workloads.

## Risks
Behavior depends on host malloc semantics and `malloc_usable_size` availability. Stress timing and resource use can vary across platforms.

## Test/Build Signals
A successful run without crashes or allocator assertion failures indicates basic threaded malloc/free behavior remains compatible with the sanitizer test environment.
