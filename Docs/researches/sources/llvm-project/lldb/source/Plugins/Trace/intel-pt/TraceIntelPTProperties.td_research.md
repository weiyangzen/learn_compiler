# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTProperties.td

## Purpose
This TableGen file defines global `plugin.trace.intel-pt` settings that control Intel PT decoding safeguards.

## Important APIs/data structures
It defines `InfiniteDecodingLoopVerificationThreshold` with default `10000` and `ExtremelyLargeDecodingThreshold` with default `500000`, both as global unsigned 64-bit settings under the `traceintelpt` definition.

## Control flow
There is no runtime control flow here. TableGen emits property definitions and enum indexes included by `TraceIntelPT.cpp`, where `PluginProperties` reads values from LLDB settings.

## Dependencies
The file includes `PropertiesBase.td` and depends on LLDB's property generation pipeline.

## Integration points
Generated properties are registered by `TraceIntelPT::DebuggerInitialize` and read through `TraceIntelPT::GetGlobalProperties`. Lower-level decoder code uses these settings to detect infinite loops or abort extremely large PSB-block decoding.

## Risks
Changing defaults can affect performance and error reporting for large traces. Setting names are user-facing and should remain stable. Descriptions must remain aligned with actual decoder behavior.

## Test/build signals
Build success requires generation of `TraceIntelPTProperties.inc` and enum includes. Tests should verify settings appear under `plugin.trace.intel-pt` and affect decoder guard thresholds.
