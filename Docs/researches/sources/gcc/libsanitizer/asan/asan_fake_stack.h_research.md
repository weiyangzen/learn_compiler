# Research: sources/gcc/libsanitizer/asan/asan_fake_stack.h

## Purpose
This header defines the fake-stack data layout and API used to implement ASan's stack-use-after-return detection. It explains the storage scheme and provides the methods needed by runtime code and compiler-generated hooks.

## Important APIs/Data Structures
`FakeFrame` stores per-frame magic, descriptor, PC, and real-stack address. `FakeStack` provides layout helpers such as `SizeRequiredForFlags`, `FlagsOffset`, `NumberOfFrames`, `GetFlags`, `GetFrame`, and `BytesInSizeClass`, plus operational methods `Create`, `Destroy`, `Allocate`, `Deallocate`, `PoisonAll`, `AddrIsInFakeStack`, `GC`, and `ForEachFakeFrame`. `ResetTLSFakeStack()` exposes the TLS cache reset hook.

## Control Flow
The header describes the intended flow: create one mmap-backed fake stack per thread, allocate fake frames by size class, preserve frames after function exit to catch stale accesses, and later reclaim them via reuse or garbage collection. The interface also makes clear that deallocation is just clearing the saved flag pointer, with poisoning handled by the implementation.

## Dependencies
The file depends only on common sanitizer types, but semantically it relies on ASan stack instrumentation, thread stack-size knowledge, and shadow-memory poisoning implemented in the `.cpp`.

## Integration Points
`asan_fake_stack.cpp` implements this contract, while thread code uses it to own per-thread fake stacks and compiler-generated hooks depend on the exact number of size classes and layout formulas. Report code later interprets poisoned fake-stack shadow as a use-after-return signal.

## Risks
This header encodes nontrivial invariants about alignment, flag placement, and frame-size classes. Changes here must stay synchronized with the implementation and with compiler instrumentation that expects exactly 11 size classes and the saved-flag-pointer convention.

## Test/Build Signals
The compile-time `COMPILER_CHECK(kNumberOfSizeClasses == 11)` is a direct ABI guard. Runtime validation comes from fake-stack allocation/free hooks and tests that probe `__asan_addr_is_in_fake_stack` or trigger use-after-return reports.
