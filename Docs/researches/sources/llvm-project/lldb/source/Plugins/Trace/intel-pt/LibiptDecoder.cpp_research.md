# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/LibiptDecoder.cpp

## Purpose
Implements the low-level Intel PT decoding pipeline using libipt. It configures libipt decoders, reads target memory through LLDB, splits traces into PSB blocks, decodes instructions/events into `DecodedThread`, and handles per-thread and system-wide/per-CPU trace reconstruction.

## Important APIs/data structures
- Decoder helpers: `CreateBasicLibiptConfig`, `CreateInstructionDecoder`, `CreateQueryDecoder`, `SetupMemoryImage`, `ReadProcessMemory`.
- RAII decoder pointers: `PtInsnDecoderUP` and `PtQueryDecoderUP`.
- `PSBBlockAnomalyDetector`: detects likely infinite decode loops or very large sequential decode anomalies.
- `PSBBlockDecoder`: decodes one PSB-delimited block, processes events, appends instructions, and enforces optional TSC bounds.
- Public functions: `DecodeSingleTraceForThread`, `DecodeSystemWideTraceForThread`, `SplitTraceIntoPSBBlock`, and `FindLowestTSCInTrace`.

## Control flow
Raw buffers are first split with a query decoder at PSB sync points. Single-thread decoding walks PSB blocks sequentially, creating an instruction decoder per block and optionally using the next block's starting IP for parallel decode continuation. System-wide decoding iterates continuous execution intervals from perf context-switch data, emits timing/CPU events, reports gaps, and decodes only PSB blocks belonging to the interval, truncating when TSC exceeds the execution end. Event processing records TSCs, disable events, and overflow errors before instruction decoding continues.

## Dependencies
Depends on libipt C APIs, `TraceIntelPT` CPU/configuration/properties, LLDB `Process::ReadMemory`, `DecodedThread`, `PerfContextSwitchDecoder`, LLVM `Expected`/`Error`, and LLDB trace event enums.

## Integration points
Called by `ThreadDecoder::DoDecode` and by system-wide Intel PT decoding paths. It is the only layer in this subset that directly speaks libipt and converts raw packet streams into LLDB trace items.

## Risks
Decoder correctness depends on matching CPU configuration, valid process memory reads for instruction bytes, and accurate TSC conversion/context-switch data. Some anomaly handling records fatal custom errors but keeps already appended data. `SplitTraceIntoPSBBlock` skips PSBs whose first events cannot be decoded, which may merge or hide problematic blocks.

## Test/build signals
Requires libipt headers/library and Intel PT plugin build enabled. Tests should include empty traces, PSB splitting, traces with disabled/overflow events, traces missing TSCs, system-wide gaps, bad memory mappings, and infinite-loop anomaly thresholds.
