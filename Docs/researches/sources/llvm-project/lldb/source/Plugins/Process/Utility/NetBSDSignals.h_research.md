# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NetBSDSignals.h

## Purpose
`NetBSDSignals.h` declares LLDB's NetBSD-specific signal table class.

## Important APIs/data structures
It defines `class NetBSDSignals : public UnixSignals` with a constructor and private `Reset` override.

## Control flow
Object initialization fills the inherited signal table with NetBSD entries.

## Dependencies
It depends on `lldb/Target/UnixSignals.h`.

## Integration points
NetBSD platform/process code selects this class for target signal metadata.

## Risks
This declaration has no safeguards against selecting it for the wrong OS; platform code must instantiate the correct signal subclass.

## Test/build signals
NetBSD LLDB builds and signal-stop tests provide coverage.
