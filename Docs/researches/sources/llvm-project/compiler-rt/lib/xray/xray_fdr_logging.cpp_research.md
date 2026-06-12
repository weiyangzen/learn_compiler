# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_logging.cpp

## Purpose

`xray_fdr_logging.cpp` implements the XRay Flight Data Recorder log mode: initialization, per-thread handler state, record capture, finalization, in-memory iteration, and optional file flushing.

## Important APIs and Data Structures

Global atomics track logging and flush status. `ThreadLocalData` holds the current `Buffer`, queue pointer, placement storage for `FDRLogWriter`, and placement storage for `FDRController`. The file owns the global `BufferQueue`, threshold ticks, ticks-per-second cache, pthread TLS key, `fdrIterator()`, `fdrLoggingInit()`, `fdrLoggingFinalize()`, handlers for arg0/arg1/custom/typed events, `fdrLoggingFlush()`, and `fdrLogDynamicInitializer()`.

## Control Flow

Initialization parses FDR options, creates or reinitializes the buffer queue, creates a TLS destructor key, computes the cycle threshold, installs handlers, installs the buffer iterator, and marks the mode initialized. Handlers read TSC/CPU, use a recursion guard, lazily set up thread-local writer/controller state, and dispatch event kinds to `FDRController`. Finalization flips the queue to finalizing. Flushing waits the grace period, removes the iterator, flushes the current thread buffer, then either skips file output or writes a header and all used buffers with `BufferExtents` metadata.

## Dependencies

It depends on sanitizer atomics, allocator/common helpers, pthreads, time APIs, XRay public interfaces and records, `BufferQueue`, FDR flags/controller/writer, global flags, recursion guard, TSC utilities, and log writer utilities.

## Integration Points

It registers the `"xray-fdr"` mode with `xray_log_interface.cpp`, installs handlers through `xray_interface.cpp`, and produces buffers consumed by `__xray_log_process_buffers()` or by file flushing.

## Risks

Thread-local setup avoids allocation and destructors in hot paths; changes can reintroduce instrumented allocation deadlocks. Flush/finalize ordering must let threads release buffers before serialization. The iterator uses static iteration state and temporary allocated serialized buffers, so concurrent processing assumptions are narrow.

## Test and Build Signals

Signals include FDR runtime tests for initialization, finalize/flush cycles, environment/config parsing, custom and typed events, no-file flushing, buffer iterator processing, and multi-thread shutdown with TLS destructors.
