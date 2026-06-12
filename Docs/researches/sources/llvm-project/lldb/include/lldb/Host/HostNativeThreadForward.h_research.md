# Research: sources/llvm-project/lldb/include/lldb/Host/HostNativeThreadForward.h

## Purpose
Forward-declares or aliases the native thread type without requiring the full platform implementation header.

## Important APIs/Data Structures
Provides the forward-facing `HostNativeThread` declaration/alias needed by headers that only store or reference the type.

## Control Flow
Compile-time include indirection keeps dependencies lighter for host thread declarations.

## Dependencies
Depends on platform macros and forward declarations.

## Integration Points
Used by `HostThread` and related headers to avoid including heavier native thread implementation details.

## Risks
Forward declarations must match the actual selected native thread definition exactly.

## Test/Build Signals
Build signal is successful separate inclusion before full native thread headers.
