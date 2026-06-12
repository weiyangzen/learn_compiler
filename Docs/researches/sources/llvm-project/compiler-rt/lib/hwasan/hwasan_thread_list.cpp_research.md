# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_thread_list.cpp

## Purpose

`hwasan_thread_list.cpp` owns the singleton construction for HWASan's thread registry and the thread argument/return-value tracker. It provides globally accessible references after runtime initialization.

## Important APIs and Data Structures

The file defines static pointers `hwasan_thread_list` and `thread_data`, accessors `hwasanThreadList()` and `hwasanThreadArgRetval()`, and initializer `InitThreadList(uptr storage, uptr size)`. The constructed types are `HwasanThreadList` and `ThreadArgRetval`.

## Control Flow

`InitThreadList` checks that neither singleton was previously initialized, creates aligned static placeholder storage for each object, and uses placement new to construct the registry with caller-provided storage bounds and an empty argument/retval tracker. Later accessors simply dereference the initialized pointers.

## Dependencies

The file depends on `hwasan_thread_list.h`, sanitizer placement new, and `sanitizer_thread_arg_retval.h`.

## Integration Points

HWASan runtime initialization calls `InitThreadList` before creating threads. `hwasan_thread.cpp` and the LSan bridge use `hwasanThreadList()` and `hwasanThreadArgRetval()` for locking, scanning, and tracking additional thread context pointers.

## Risks

Initialization order matters: callers must not use the accessors before `InitThreadList`. The passed storage region must satisfy the layout and alignment requirements documented in the header, or thread/ring-buffer allocation will fail later.

## Test/Build Signals

Signals include successful HWASan startup, no duplicate initialization checks firing, correct placement-new construction without dynamic allocation, and stable LSan scans through the argument/retval tracker.
