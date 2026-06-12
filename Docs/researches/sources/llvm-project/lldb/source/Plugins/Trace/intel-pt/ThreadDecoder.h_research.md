# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/ThreadDecoder.h

## Purpose
Declares the per-thread Intel PT decoder wrapper. It owns a thread reference, the parent `TraceIntelPT`, and an optional cached decoded result.

## Important APIs/data structures
- Constructor `ThreadDecoder(const ThreadSP &, TraceIntelPT &)`.
- `Decode()`: lazily returns `DecodedThreadSP`.
- `FindLowestTSC()`: returns optional lowest TSC or setup/read error.
- Private `DoDecode()`: implementation hook for full decode.
- Members: `m_thread_sp`, `m_trace`, and `m_decoded_thread`.

## Control flow
Consumers call `Decode` when they need decoded items and `FindLowestTSC` when they only need timing metadata. Copy construction/assignment are deleted to keep cache ownership unambiguous.

## Dependencies
Includes `DecodedThread`, Intel PT forward declarations, libipt header, LLDB `Process`, `FileSpec`, and optional support.

## Integration points
Acts as the bridge between `TraceIntelPT` thread-buffer storage and decoded data consumed by `TraceCursorIntelPT` and info commands.

## Risks
The decoder keeps a reference to `TraceIntelPT`, so it must not outlive the trace owner. Cached decoding means changes in underlying trace data require creating a new decoder.

## Test/build signals
Build validates the public API against `ThreadDecoder.cpp` and Intel PT consumers. Tests should check lazy behavior, non-copyability assumptions, and low-TSC lookup.
