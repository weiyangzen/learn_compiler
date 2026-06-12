# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/OpenBSDSignals.h

## Purpose
`OpenBSDSignals.h` declares LLDB's OpenBSD-specific `UnixSignals` subclass.

## Important APIs/data structures
It defines `class OpenBSDSignals : public UnixSignals` with a constructor and private `Reset` override.

## Control flow
The class initializes platform signal metadata during construction by resetting the inherited table.

## Dependencies
It depends on `lldb/Target/UnixSignals.h`.

## Integration points
OpenBSD platform and process plugins use it for signal names and debugger policies.

## Risks
The class is intentionally small; correctness depends on the `.cpp` numeric table and correct platform selection.

## Test/build signals
OpenBSD-specific LLDB tests should verify signal reporting and stop behavior.
