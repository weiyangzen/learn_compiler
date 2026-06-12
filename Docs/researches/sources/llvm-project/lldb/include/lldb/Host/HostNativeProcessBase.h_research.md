# Research: sources/llvm-project/lldb/include/lldb/Host/HostNativeProcessBase.h

## Purpose
Declares the common base for platform-native process wrappers.

## Important APIs/Data Structures
`HostNativeProcessBase` stores a process ID, exposes validity and process ID access, and supplies shared comparison/identity semantics for derived native process handles.

## Control Flow
Platform subclasses initialize the base with a PID/handle state, then extend it with OS-specific behavior. Consumers can still query common process identity through the base API.

## Dependencies
Uses LLDB pid types and private definitions.

## Integration Points
Base contract below `HostNativeProcess` and above platform process implementations.

## Risks
A valid PID does not necessarily imply a live process; callers need platform checks for liveness. Derived classes must keep base identity synchronized with native handles.

## Test/Build Signals
Tests should cover default/invalid construction, PID retrieval, validity checks, and platform subclass conversions.
