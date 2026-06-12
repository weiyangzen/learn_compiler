# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCData.h

## Purpose
Declares `CFCData`, LLDB's RAII helper for `CFDataRef` values.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFDataRef>`.
- Declares constructors, copy assignment, `GetLength`, `GetBytePtr`, and static `Serialize`.
- `Serialize` accepts `CFPropertyListRef`, property-list format, and option flags.

## Control Flow
The header establishes a thin wrapper API; ownership and CoreFoundation calls are implemented in `CFCData.cpp`.

## Dependencies
Depends on `CFCReleaser.h` and CoreFoundation type declarations.

## Integration Points
Used by CoreFoundation C++ wrapper consumers and included by `CoreFoundationCPP.h`.

## Risks
Raw pointer access can outlive data if callers store it after wrapper destruction. Serialization callers need to handle null results.

## Test/Build Signals
Compilation on Apple platforms and property-list serialization tests provide the main signals.
