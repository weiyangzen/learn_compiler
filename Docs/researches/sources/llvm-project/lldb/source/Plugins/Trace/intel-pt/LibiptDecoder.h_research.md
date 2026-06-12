# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/LibiptDecoder.h

## Purpose
Declares the Intel PT decoding entry points and PSB/context execution data structures used by the plugin. It defines the public contract for converting raw Intel PT buffers into a `DecodedThread`.

## Important APIs/data structures
- `PSBBlock`: PSB offset, optional TSC, block size, and optional starting IP.
- `IntelPTThreadContinousExecution`: context-switch execution interval plus associated PSB blocks, sortable by time.
- `DecodeSingleTraceForThread`: decodes a per-thread trace buffer.
- `DecodeSystemWideTraceForThread`: decodes one thread from per-CPU buffers and execution intervals.
- `SplitTraceIntoPSBBlock`: extracts PSB-delimited continuous blocks.
- `FindLowestTSCInTrace`: finds first timing packet after initial sync.

## Control flow
Callers choose the decoding mode based on how trace data was collected. Both modes append into an existing `DecodedThread`, while setup failures are reported as `llvm::Error`. PSB splitting can require TSCs when system-wide timing needs them.

## Dependencies
Includes `DecodedThread`, `PerfContextSwitchDecoder`, Intel PT forward declarations, `intel-pt.h`, and optional support. It relies on `TraceIntelPT` but avoids including its full definition via forward declarations.

## Integration points
`ThreadDecoder` uses `FindLowestTSCInTrace` and `DecodeSingleTraceForThread`. Multi-CPU trace code associates `PSBBlock`s with `ThreadContinuousExecution` values before calling `DecodeSystemWideTraceForThread`.

## Risks
The struct name `IntelPTThreadContinousExecution` contains a spelling error retained in the API, so renaming would be source-breaking. Callers must provide buffers whose lifetime outlives decoding because `ArrayRef` does not own data.

## Test/build signals
Header build requires libipt and Intel PT packet types. Decoder tests should validate public function errors and successful population of `DecodedThread` across per-thread and per-CPU trace modes.
