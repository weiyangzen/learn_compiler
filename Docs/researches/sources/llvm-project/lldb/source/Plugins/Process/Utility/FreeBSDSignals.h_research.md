# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/FreeBSDSignals.h

## Purpose
`FreeBSDSignals.h` declares the FreeBSD specialization of LLDB's Unix signal metadata.

## Important APIs/data structures
It defines `class FreeBSDSignals : public UnixSignals` with a public constructor and private `Reset` override.

## Control flow
The class follows the standard `UnixSignals` pattern: construction resets the inherited signal table to platform-specific contents.

## Dependencies
It depends on `lldb/Target/UnixSignals.h` and the `lldb_private` namespace.

## Integration points
FreeBSD process and platform plugins select this class when they need FreeBSD signal behavior for stop decisions and user-facing signal descriptions.

## Risks
The header intentionally exposes only the platform type. Behavioral correctness depends entirely on the `.cpp` table staying aligned with FreeBSD kernel constants.

## Test/build signals
Any FreeBSD LLDB build must compile this subclass. Signal tests should verify that a FreeBSD process reports expected names and stop/suppress defaults.
