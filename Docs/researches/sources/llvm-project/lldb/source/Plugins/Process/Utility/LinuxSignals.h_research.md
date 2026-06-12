# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/LinuxSignals.h

## Purpose
`LinuxSignals.h` declares the Linux specialization of LLDB's Unix signal table.

## Important APIs/data structures
It defines `class LinuxSignals : public UnixSignals` with a constructor and private `Reset` override.

## Control flow
Instances initialize inherited signal metadata by resetting to Linux-specific values.

## Dependencies
It depends on `lldb/Target/UnixSignals.h`.

## Integration points
Linux process and platform plugins instantiate this class for platform-correct signal behavior.

## Risks
The header is minimal; correctness depends on the implementation table and the platform selecting the right subclass.

## Test/build signals
Linux process tests and stop-reason tests validate signal names, suppression, stop, and notify behavior.
