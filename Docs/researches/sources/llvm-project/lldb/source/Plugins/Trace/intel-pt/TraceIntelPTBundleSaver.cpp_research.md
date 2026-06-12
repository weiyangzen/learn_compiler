# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTBundleSaver.cpp

## Purpose
This file implements saving a live or postmortem Intel PT trace into a self-contained bundle directory containing `trace.json`, raw thread or CPU trace files, context-switch traces, and copied modules.

## Important APIs/data structures
Important helpers are `GetRelativePath`, `WriteBytesToDisk`, `SaveTraceBundleDescription`, `BuildThreadsSection`, `WriteContextSwitchTrace`, `WriteIntelPTTrace`, `BuildCpusSection`, `BuildModulesSection`, `BuildProcessSection`, `BuildProcessesSection`, `BuildKernelSection`, and `TraceIntelPTBundleSaver::SaveToDisk`. The JSON output uses `JSONTraceBundleDescription`, `JSONProcess`, `JSONThread`, `JSONCpu`, `JSONModule`, and `JSONKernel`.

## Control flow
`SaveToDisk` creates the output directory, fetches CPU info, resolves the directory, builds optional CPU data, then writes either a kernel section or process sections depending on trace mode. Per-thread mode writes one raw Intel PT file per traced thread; per-CPU mode writes CPU Intel PT traces plus context-switch traces, optionally compacted to relevant process IDs. Module saving copies absolute module files into a mirrored `modules` directory and records load addresses and UUIDs.

## Dependencies
The saver depends on LLDB trace binary data callbacks, process/thread/module/section APIs, LLVM JSON and filesystem utilities, Intel PT data kind constants, `PerfContextSwitchDecoder` filtering, and the JSON serialization functions.

## Integration points
It is called by `TraceIntelPT::SaveToDisk` and produces bundles consumed by `TraceIntelPTBundleLoader`. It bridges the live trace data API, module symbolication state, and portable bundle schema.

## Risks
Copying modules can fail or skip non-absolute/memory-only modules, reducing replay fidelity. Compact per-CPU saving can omit CPUs whose context-switch trace has no relevant process data. `BuildKernelSection` assumes exactly one kernel process and at least one module. The relative path helper assumes saved paths are under the destination directory.

## Test/build signals
Tests should save and reload per-thread and per-CPU traces, verify raw files and copied modules exist, validate compact filtering behavior, and cover write failures. Build requires linkage with LLDB target/core libraries and context-switch filtering helpers.
