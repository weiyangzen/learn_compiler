# Research: sources/gcc/libsanitizer/asan/asan_fake_stack.cpp

## Purpose
This file implements ASan's fake-stack mechanism for detecting stack-use-after-return and dynamic alloca overflows. It allocates per-thread fake frames, poisons them on free, and exposes compiler/runtime hooks for stack frame allocation and deallocation.

## Important APIs/Data Structures
The central implementation type is `FakeStack`, defined in `asan_fake_stack.h`, with helper constants `kMagic1/2/4/8` and alloca redzone constants. Important functions are `FakeStack::Create`, `Allocate`, `GC`, `Destroy`, `AddrIsInFakeStack`, `OnMalloc`, `OnFree`, and the exported hooks `__asan_stack_malloc_<id>`, `__asan_stack_free_<id>`, `__asan_get_current_fake_stack`, `__asan_addr_is_in_fake_stack`, `__asan_alloca_poison`, and `__asan_allocas_unpoison`.

## Control Flow
Per-thread fake-stack lookup flows through `GetFakeStackFast` or `GetFakeStackFastAlways`, optionally caching the result in TLS. On compiler-inserted stack malloc hooks, `OnMalloc` allocates a fake frame from the appropriate size class and unpoisons the user portion while preserving redzones. On compiler-inserted free hooks, `OnFree` clears the allocation flag and poisons the whole frame with the use-after-return magic. `GC` runs after no-return events to reclaim fake frames whose real stack slots are now below the current stack position. Separate alloca hooks poison left and right redzones around dynamically sized stack allocations.

## Dependencies
The implementation depends on allocator/mmap helpers, shadow poisoning utilities, runtime flags, and thread access for current stack bounds. It also relies on compiler instrumentation conventions, especially the fixed set of size classes and the fake-frame magic fields updated by instrumented code.

## Integration Points
This is tightly coupled to compiler-emitted ASan stack instrumentation and to thread objects that own or lazily create fake stacks. Its poisoned shadow bytes are later decoded by `asan_errors.cpp` as `stack-use-after-return` or dynamic stack overflow categories.

## Risks
Correctness depends on several low-level assumptions: default-stack bounds, frame-alignment math, signal-safety of allocation flags, and compiler/runtime agreement on fake-frame layout and size-class numbering. Unsupported control-transfer mechanisms can also cause false positives or delayed reclamation, which the code acknowledges in comments.

## Test/Build Signals
The exported `__asan_stack_malloc_*` and `__asan_stack_free_*` symbols are core ABI for compiler instrumentation, so linkage is a strong signal. Behavior is typically validated by use-after-return and alloca-overflow tests that inspect whether stack memory stays poisoned after returns and is unpoisoned correctly for live frames.
