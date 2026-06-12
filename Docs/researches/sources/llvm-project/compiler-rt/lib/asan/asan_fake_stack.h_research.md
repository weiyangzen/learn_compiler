# Research: sources/llvm-project/compiler-rt/lib/asan/asan_fake_stack.h

## Purpose
This header declares the fake stack allocator layout used to detect stack-use-after-return and provides inline geometry helpers shared with compiler-facing hooks.

## Important APIs/Data Structures
`FakeFrame` stores compiler-written `magic`, `descr`, `pc`, and runtime `real_stack`. `FakeStack` defines size classes from 64 bytes to 64 KiB, frame/flag sizing helpers, `Create`, `Destroy`, `Allocate`, `Deallocate`, `PoisonAll`, `AddrIsInFakeStack`, `HandleNoReturn`, `GC`, and `ForEachFakeFrame`.

## Control Flow
The fake stack is one mmap-backed object. Flags start at `kFlagsOffset`; frame storage follows all flag bytes. `GetFlags()` and `GetFrame()` compute addresses from `this`, `stack_size_log`, and class id without extra metadata lookups. Deallocation writes through `SavedFlagPtr()` stored in the right redzone.

## Dependencies
It depends on sanitizer common integer and callback definitions. Implementation relies on ASan shadow poisoning and thread state.

## Integration Points
Compiler-generated stack malloc/free functions use class ids that must match `kNumberOfSizeClasses`. `AsanThread` owns fake stacks and report code can iterate ranges.

## Risks
Alignment math is delicate: frame starts must satisfy class-size alignment for stack layout code. `kNumberOfSizeClasses` is compile-checked against generated interfaces. Any change to redzone layout must preserve `SavedFlagPtr()`.

## Test/Build Signals
Build checks catch class-count mismatch. Runtime tests should stress large and small fake frames, address lookup, no-return GC, and use-after-return reports.
