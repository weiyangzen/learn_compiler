# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTJSONStructs.h

## Purpose
This header defines the C++ representation of Intel PT trace bundle JSON and declares serialization/parsing helpers.

## Important APIs/data structures
The main structs are `JSONModule`, `JSONThread`, `JSONProcess`, `JSONCpu`, `JSONKernel`, and `JSONTraceBundleDescription`. `JSONTraceBundleDescription` stores bundle type, `pt_cpu` metadata, optional processes, optional CPU traces, optional Linux perf zero/TSC conversion, and optional kernel metadata. It declares `GetCpuIds` and `toJSON`/`fromJSON` overloads for all bundle elements.

## Control flow
The header has no direct control flow, but its struct layout defines the loader/saver schema. Optional fields encode the bundle mode: thread traces under processes, CPU traces with context switches, or kernel-only CPU traces.

## Dependencies
It depends on LLDB trace gdb-remote packet structures for `JSONUINT64` and `LinuxPerfZeroTscConversion`, LLDB scalar types, LLVM JSON, libipt `pt_cpu`, and standard optional/vector/string support.

## Integration points
`TraceIntelPTBundleLoader`, `TraceIntelPTBundleSaver`, and `TraceIntelPT` use these structs as their shared bundle contract. The schema text in the loader should remain synchronized with these declarations.

## Risks
Schema evolution is manual across this header, its implementation, and loader schema text. Optional process and CPU fields can express invalid combinations unless parser validation remains strict.

## Test/build signals
Build success requires libipt and LLDB packet JSON types. Tests should validate compile-time inclusion from loader/saver and runtime JSON parse/serialize compatibility.
