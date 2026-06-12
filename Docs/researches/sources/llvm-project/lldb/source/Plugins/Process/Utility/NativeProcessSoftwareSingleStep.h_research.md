# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeProcessSoftwareSingleStep.h

## Purpose
`NativeProcessSoftwareSingleStep.h` declares a helper class for setting up software single stepping in native process implementations.

## Important APIs/data structures
`NativeProcessSoftwareSingleStep` exposes a static `SetupSoftwareSingleStepping` taking a `NativeProcessProtocol`, `NativeRegisterContext`, and `ArchSpec`.

## Control flow
The API is a one-shot setup operation: predict post-instruction PCs and install breakpoints, returning `Status` for success or failure.

## Dependencies
It depends on `NativeProcessProtocol`, `NativeRegisterContext`, `ArchSpec`, and `Status` through includes and forward declarations.

## Integration points
Native process plugins call this when implementing `SingleStep` behavior without hardware support.

## Risks
The header hides important lifecycle details: callers must later handle temporary breakpoint cleanup and stop interpretation in their process plugin.

## Test/build signals
Build coverage comes from native process plugins. Behavioral tests should verify stepping semantics on targets that force software stepping.
