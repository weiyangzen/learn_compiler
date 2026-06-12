# Research: sources/gcc/libsanitizer/hwasan/hwasan_thread_list.cpp

## Purpose
Provides the singleton bootstrap for HWASan's live-thread registry and the auxiliary `ThreadArgRetval` storage used by leak-analysis integration.

## Important APIs/data structures
Holds two file-local singleton pointers: `hwasan_thread_list` and `thread_data`. Exports accessors `hwasanThreadList()` and `hwasanThreadArgRetval()`, plus `InitThreadList(uptr storage, uptr size)` that constructs both singletons in static aligned placeholders with placement new.

## Control flow
Initialization is one-shot. `InitThreadList` asserts both singleton pointers are null, constructs `HwasanThreadList` over a caller-provided memory region, then constructs `ThreadArgRetval`. After initialization, the accessors simply dereference the stored singleton pointers.

## Dependencies
Depends on `hwasan_thread_list.h`, sanitizer placement new, and `sanitizer_thread_arg_retval.h`. The actual thread-list logic lives in the header-defined `HwasanThreadList` class rather than this translation unit.

## Integration points
Called during HWASan runtime startup after a storage region has been reserved for thread objects and stack ring buffers. All later thread creation, reporting, and LSan queries go through the singleton accessors initialized here.

## Risks
The code assumes a single initialization path and static storage lifetime. Reinitialization is forbidden by `CHECK_EQ` and there is no teardown path. Because the thread list uses caller-provided memory, correctness also depends on upstream size/alignment calculations performed elsewhere.

## Test/build signals
The strongest signal is successful startup initialization and singleton access. This file is intentionally minimal; most meaningful verification happens when the registry is exercised by thread creation and reporting paths.
