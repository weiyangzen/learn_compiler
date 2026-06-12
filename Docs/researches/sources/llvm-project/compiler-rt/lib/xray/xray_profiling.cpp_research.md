# Research: sources/llvm-project/compiler-rt/lib/xray/xray_profiling.cpp

## Purpose

`xray_profiling.cpp` implements the `"xray-profiling"` log mode, which records per-thread call tries and flushes compact profiling data.

## Important APIs and Data Structures

Global atomics track profiler status and flush status. Thread-local storage includes `ThreadBuffers`, placement storage for `FunctionCallTrie::Allocators` and `FunctionCallTrie`, `ProfilingData` atomic pointers, recursion guards, initialization guards, and an exit latch. The file defines `profilingLoggingInit()`, `profilingFinalize()`, `profilingFlush()`, handlers, cleanup/post helpers, compiler-defined flag parsing, and dynamic mode registration.

## Control Flow

Initialization parses profiler flags, resets the collector, initializes the global buffer queue, creates a pthread key and atexit handler once, installs the collector iterator and handlers, and marks the profiler initialized. Handlers read TSC, guard against recursion, lazily create per-thread buffers/allocators/trie, record entries and exits, or post trie data during finalization. Finalization marks the buffer queue finalizing, waits a grace period, posts current-thread data, serializes collector data, and marks finalized. Flush writes collector buffers unless `no_flush` is set, resets the collector, and returns to uninitialized state.

## Dependencies

It depends on sanitizer atomics/flags, pthreads, XRay public interfaces, `BufferQueue`, global flags, profiling flags, recursion guard, TSC utilities, profile collector, and log writer utilities.

## Integration Points

It registers with `xray_log_interface.cpp`, installs handlers through `xray_interface.cpp`, stores profile data in `FunctionCallTrie`, and hands completed data to `profileCollectorService`.

## Risks

Signal/reentrancy guards are central to avoiding cleanup or allocation inside unsafe contexts. Thread-exit and atexit paths can race with finalization. The dynamic initializer selects `"xray_profiling"` with an underscore while registering `"xray-profiling"`, which is a notable integration risk.

## Test and Build Signals

Signals include profiling mode init/finalize/flush tests, recursive handler suppression, thread-exit collection, atexit flushing, option parsing, no-flush behavior, and profile decoding for nested call stacks.
