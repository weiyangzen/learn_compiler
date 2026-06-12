# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTBundleLoader.cpp

## Purpose
This file implements loading of Intel PT trace bundles from JSON into LLDB targets, processes, modules, postmortem threads, and a shared `TraceIntelPT` instance.

## Important APIs/data structures
Key functions are `NormalizePath`, `ParseModule`, `CreateJSONError`, `ParseThread`, `CreateEmptyProcess`, `ParseProcess`, `ParseKernel`, `LoadBundle`, `GetSchema`, `AugmentThreadsFromContextSwitches`, `CreateTraceIntelPTInstance`, `NormalizeAllPaths`, and `Load`. `ParsedProcess` carries the created target plus its postmortem threads.

## Control flow
`Load` parses the JSON into `JSONTraceBundleDescription`, normalizes all relative paths against the bundle directory, augments process thread lists from context-switch traces when per-CPU data is present, creates processes/modules/threads, and then creates the final trace instance. User-mode bundles parse declared processes; kernel bundles synthesize one process with fake CPU threads and load the kernel image.

## Dependencies
The loader depends on JSON structs, `ThreadPostMortemTrace`, `ProcessTrace`, LLDB debugger target creation, module specs, section load addresses, Intel PT data kind constants, and perf context-switch decoding for thread augmentation.

## Integration points
It is the factory used by `TraceIntelPT::CreateInstanceForTraceBundle` and by plugin registration. It attaches the created trace to each parsed target and converts bundle paths/modules into LLDB runtime objects that later decoders and symbolication use.

## Risks
Partial load failures must delete targets created earlier, so cleanup correctness matters. Module parsing assumes load addresses and local files are usable. Context-switch augmentation requires TSC conversion and can silently ignore threads for processes not declared in the bundle. Kernel mode uses a synthetic PID and one thread per CPU rather than real kernel threads.

## Test/build signals
Tests should load valid per-thread, per-CPU, and kernel bundles; verify relative path normalization; assert target cleanup on malformed modules; check helpful JSON schema errors; and confirm context-switch traces add missing process threads.
