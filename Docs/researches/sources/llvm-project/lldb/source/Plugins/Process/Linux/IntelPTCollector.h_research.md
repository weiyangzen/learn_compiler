# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTCollector.h

## Purpose
Declares the main Linux Intel PT trace manager used by the native Linux process plugin.

## Important APIs/data structures
The public API includes support probing, lifecycle notifications (`ProcessDidStop`, `ProcessWillResume`, thread created/destroyed), trace packet handlers, binary data retrieval, and `Clear`. The object owns explicit thread traces and at most one active process-trace strategy.

## Control flow
The declaration separates remote packet operations from process lifecycle hooks. Private overloads handle single-tid start/stop and TSC conversion parameter lookup, while public methods expose packet-level behavior to `NativeProcessLinux`.

## Dependencies
The header includes Intel PT strategy classes, `Perf.h`, `NativeProcessProtocol`, `Status`, trace packet structures, Linux perf and mmap headers, and LLDB integral types.

## Integration points
`NativeProcessLinux` embeds this class as `m_intel_pt_collector`. The collector mediates between LLDB's remote trace protocol and lower-level perf event objects.

## Risks
Only one process trace can be active at a time; explicit thread traces are separate state and must be kept disjoint when process tracing starts. Consumers must call lifecycle hooks around process resume/stop to keep per-core trace buffers coherent.

## Test/build signals
Header-level signals include successful compilation with Linux perf headers and trace packet definitions. Behavioral tests should verify that process and thread lifecycle calls update tracing without leaking active perf events after `Clear`.
