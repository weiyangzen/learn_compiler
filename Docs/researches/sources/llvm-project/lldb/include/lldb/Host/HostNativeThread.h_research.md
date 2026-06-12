# Research: sources/llvm-project/lldb/include/lldb/Host/HostNativeThread.h

## Purpose
Selects the platform-native thread wrapper used by host threading abstractions.

## Important APIs/Data Structures
`HostNativeThread` is the platform-selected native thread type.

## Control Flow
Preprocessor selection includes the implementation for the current host. Higher layers use the selected type through `HostThread`.

## Dependencies
Depends on platform-specific native thread headers and the base thread contract.

## Integration Points
Feeds `HostThread`, thread launch, process monitoring, and host task management.

## Risks
Thread handle ownership, join/detach behavior, and naming support vary by host; the selected implementation must match expected `HostThread` semantics.

## Test/Build Signals
Build on each platform plus tests for thread creation, join, cancel/detach, and naming through `HostThread`.
