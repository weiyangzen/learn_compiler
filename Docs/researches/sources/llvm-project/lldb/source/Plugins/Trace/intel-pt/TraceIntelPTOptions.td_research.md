# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTOptions.td

## Purpose
This TableGen file defines LLDB command-line options for `thread trace start intel pt` and `process trace start intel pt`.

## Important APIs/data structures
It declares options for thread tracing: `--size`, `--tsc`, and `--psb-period`; and for process tracing: `--buffer-size`, `--per-cpu-tracing`, `--total-size-limit`, `--tsc`, `--psb-period`, and `--disable-cgroup-filtering`. The generated option definitions are consumed by Intel PT trace-start command objects.

## Control flow
There is no runtime control flow in this file. TableGen emits option metadata that command implementations parse into Intel PT start configuration and eventually serialize into a `jLLDBTraceStart` request.

## Dependencies
The file includes `OptionsBase.td` and depends on LLDB's option TableGen backend. Its descriptions must match `TraceIntelPT::GetStartConfigurationHelp` and the gdb-remote trace-start documentation.

## Integration points
Generated options integrate with `CommandObjectTraceStartIntelPT` and LLDB's command interpreter. The option names correspond to keys parsed by `TraceIntelPT::Start` configuration dictionaries.

## Risks
Help text can drift from runtime defaults or remote protocol semantics. The process option description mentions `--per-cpu` while the actual long option is `--per-cpu-tracing`, so user-facing wording should be watched.

## Test/build signals
Build success requires TableGen generation of command option definitions. Command tests should validate accepted option spellings, required argument types, size parsing, and generated help output.
