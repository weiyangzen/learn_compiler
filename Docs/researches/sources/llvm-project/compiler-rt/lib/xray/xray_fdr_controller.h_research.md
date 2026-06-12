# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_controller.h

## Purpose

`xray_fdr_controller.h` defines `FDRController`, the per-thread state machine that turns XRay entry, exit, tail-exit, argument, custom-event, and typed-event callbacks into compact FDR records.

## Important APIs and Data Structures

`FDRController<Version>` holds a `BufferQueue`, current `Buffer`, `FDRLogWriter`, wall-clock reader, cycle threshold, latest TSC/CPU, PID/TID, first-buffer state, and counters for rewindable enters and tail exits. Public methods include `functionEnter()`, `functionExit()`, `functionTailExit()`, `functionEnterArg()`, `customEvent()`, `typedEvent()`, and `flush()`.

## Control Flow

Handlers call public methods with a function id, TSC, and CPU. The controller prepares a buffer, emits new-buffer/walltime/PID metadata on first use, emits CPU or TSC-wrap preamble metadata when needed, writes function or event records, and returns/replaces buffers when they fill or the queue finalizes. Short functions below `CycleThreshold` may be erased by rewinding previous records.

## Dependencies

It depends on XRay public record types, `BufferQueue`, `FDRLogWriter`, sanitizer helpers such as `GetTid()` and `internal_getpid()`, wall-clock APIs, and metadata/function record layouts.

## Integration Points

`xray_fdr_logging.cpp` constructs one controller per thread inside thread-local storage and dispatches runtime handlers to it. `FDRLogWriter` performs the byte writes and extents updates consumed by flushing and buffer iteration.

## Risks

Generation checks protect against buffers invalidated by reinitialization, but every rewind and preamble path must maintain `LatestTSC`, CPU, and extents consistency. The short-duration filter assumes matching enter/exit sequences. Buffer-size checks are performed by the controller, so writer methods rely on callers to reserve enough space.

## Test and Build Signals

Signals include FDR controller unit tests, log-writer tests for record shape, runtime traces with CPU migration and TSC wrap, threshold filtering tests, and multi-thread finalization tests that force buffer rotation and stale generations.
