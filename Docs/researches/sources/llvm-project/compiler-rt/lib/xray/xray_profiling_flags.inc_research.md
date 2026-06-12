# Research: sources/llvm-project/compiler-rt/lib/xray/xray_profiling_flags.inc

## Purpose

`xray_profiling_flags.inc` is the macro list defining all XRay profiling mode runtime options.

## Important APIs and Data Structures

It requires `XRAY_FLAG` and defines `per_thread_allocator_max`, `global_allocator_max`, `stack_allocator_max`, `grace_period_ms`, `no_flush`, and `buffers_max`.

## Control Flow

The file feeds struct generation, default assignment, and parser registration. Parsed values drive profiling buffer queue sizing, trie allocator capacity, collector serialization arena sizes, finalize grace period, and file flushing behavior.

## Dependencies

It depends on includers providing `XRAY_FLAG` and supporting `uptr`, `int`, and `bool` field types.

## Integration Points

`xray_profiling_flags.h` and `.cpp` include it. `FunctionCallTrie`, `profileCollectorService`, and profiling lifecycle code read the resulting values.

## Risks

Small allocator limits can truncate tries or serialized output. Large global allocator limits increase memory consumption during serialization. `no_flush` suppresses file output while still allowing collection state transitions.

## Test and Build Signals

Signals include parser help output, default memory sizing tests, profiling under constrained allocators, grace-period tests during finalization, and no-flush tests.
