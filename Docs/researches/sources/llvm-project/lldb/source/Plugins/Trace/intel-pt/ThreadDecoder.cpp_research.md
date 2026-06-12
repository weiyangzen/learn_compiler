# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/ThreadDecoder.cpp

## Purpose
Implements lazy decoding for one thread's Intel PT trace buffer. It caches decoded results and provides a lightweight query for the lowest TSC in the raw trace.

## Important APIs/data structures
- `ThreadDecoder::FindLowestTSC`: reads the thread buffer and calls `FindLowestTSCInTrace`.
- `ThreadDecoder::Decode`: returns the cached `DecodedThreadSP` or performs decoding once.
- `ThreadDecoder::DoDecode`: times decoding, creates `DecodedThread`, reads the buffer through `TraceIntelPT`, and calls `DecodeSingleTraceForThread`.

## Control flow
Both low-TSC lookup and full decode use `TraceIntelPT::OnThreadBufferRead`, which supplies an `ArrayRef<uint8_t>` to a callback. `Decode` stores the decoded result in `m_decoded_thread` after successful `DoDecode`; later calls return the cached shared pointer without reading the buffer again.

## Dependencies
Depends on `LibiptDecoder`, `TraceIntelPT`, `DecodedThread`, LLVM `MemoryBuffer` support, and the common `ThreadPostMortemTrace` header. It uses `TraceIntelPT` timers and perf TSC conversion data.

## Integration points
Owned by Intel PT trace-session state for each thread. Cursor creation and trace commands rely on `Decode` to materialize decoded data, while global timing setup may call `FindLowestTSC` to establish a beginning-of-time reference.

## Risks
The cache does not invalidate if trace buffers change, so the owning trace object must manage decoder lifetime correctly. Errors from buffer reading or libipt setup are propagated and prevent cache population.

## Test/build signals
Tests should verify decode caching, propagation of `OnThreadBufferRead` errors, timing label recording, empty trace handling, and lowest-TSC results for traces with and without timing packets.
