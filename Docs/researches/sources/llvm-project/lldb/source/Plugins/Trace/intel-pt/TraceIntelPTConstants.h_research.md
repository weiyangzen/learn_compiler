# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTConstants.h

## Purpose
This header centralizes default Intel PT trace configuration values and synthetic kernel tracing constants used by commands, help text, bundle loading, and bundle saving.

## Important APIs/data structures
Constants include `kDefaultIptTraceSize`, `kDefaultProcessBufferSizeLimit`, `kDefaultEnableTscValue`, `kDefaultPsbPeriod`, `kDefaultPerCpuTracing`, `kDefaultDisableCgroupFiltering`, `kDefaultKernelLoadAddress`, and `kDefaultKernelProcessID`.

## Control flow
There is no runtime control flow. Other files read these constants when defaulting start requests, formatting start-configuration help, or synthesizing kernel-mode process/module metadata.

## Dependencies
The file depends only on LLDB types plus C++ size and optional headers.

## Integration points
`TraceIntelPT.cpp` uses the trace-start defaults, `TraceIntelPTBundleLoader.cpp` uses kernel defaults for synthetic kernel processes and module load addresses, and saver/loader behavior must align with these values.

## Risks
The process buffer default value is `5 * 1024 * 1024`, while the inline comment says `500MB`; this mismatch can mislead users or tests. Kernel defaults assume x86 conventions and no KASLR when no explicit load address is supplied.

## Test/build signals
Build signals are simple include success. Tests should verify default start configuration output, default request values, and kernel bundle loading without an explicit kernel load address.
