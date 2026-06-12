# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/WatchpointAlgorithms.h

## Purpose
Declares algorithms that translate a user's watchpoint request into one or more hardware-watchpoint-compatible regions/resources.

## Important APIs/Data Structures
`WatchpointAlgorithms` exposes static `AtomizeWatchpointRequest`, returning `WatchpointResourceSP` objects. It also defines protected `Region { addr, size }` and `PowerOf2Watchpoints`, the default decomposition for aligned power-of-two hardware watchpoints.

## Control Flow
Given address, size, read/write flags, supported hardware feature flags, and architecture, the algorithm chooses the hardware granules needed to cover the requested byte range. The resulting resources can then be installed by process plugins.

## Dependencies
Depends on `WatchpointResource`, `ArchSpec`, `WatchpointHardwareFeature`, LLDB address types, and vectors.

## Integration Points
Target/process watchpoint setup calls this before allocating actual hardware registers. `WatchpointResource` objects returned here collect user watchpoints that share a hardware region.

## Risks
Incorrect atomization can miss bytes, watch too much memory, or exceed hardware register limits. Architecture feature flags must be interpreted conservatively when capabilities are unknown.

## Test/Build Signals
Unit tests should cover unaligned ranges, cross-granule ranges, min/max hardware sizes, architecture-specific features, and read/write flag propagation.
