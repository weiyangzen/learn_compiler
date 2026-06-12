# Research: sources/llvm-project/lldb/include/lldb/Host/HostNativeProcess.h

## Purpose
Selects the platform-native process wrapper used by low-level host debugging code.

## Important APIs/Data Structures
`HostNativeProcess` is typedefed/aliased to the platform implementation, such as Windows or POSIX/native process classes.

## Control Flow
The wrapper chooses the native-process class via platform macros. Consumers operate on the common native-process API exposed by the selected type.

## Dependencies
Depends on platform-specific native process headers and the base native process contract.

## Integration Points
Used by native debugging and process-monitoring layers that need OS process handles beyond the generic `HostProcess` wrapper.

## Risks
Platform implementation APIs must remain source-compatible. Handle ownership and process liveness semantics differ by OS.

## Test/Build Signals
Build on each supported host validates selection. Runtime tests should cover native process validity, termination, and handle lifecycle through consumers.
