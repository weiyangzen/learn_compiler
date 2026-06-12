# Research: sources/llvm-project/lldb/source/Breakpoint/WatchpointAlgorithms.cpp

## Purpose
This file implements algorithms that transform a user's requested watch range into one or more hardware watchpoint resources compatible with target constraints.

## Important APIs/Data Structures
`WatchpointAlgorithms::AtomizeWatchpointRequest` returns `std::vector<WatchpointResourceSP>`. `PowerOf2Watchpoints` returns `std::vector<Region>`, where each region has an address and size. Hardware feature bits such as `eWatchpointHardwareArmMASK` influence maximum watch size assumptions.

## Control Flow
`AtomizeWatchpointRequest` chooses region limits based on supported hardware features, calls `PowerOf2Watchpoints`, logs the transformation, and creates `WatchpointResource` objects for each region. `PowerOf2Watchpoints` rejects zero-byte requests, rounds the size up to a power of two, aligns the start address, returns a single region if it covers the request, tries one larger region when allowed, and otherwise splits the range into multiple aligned regions.

## Dependencies
It depends on `WatchpointResource`, `Process` watchpoint feature definitions, `ArchSpec` address byte size, LLVM bit utilities, logging, and standard containers.

## Integration Points
Process-level watchpoint setup uses these resources to map one logical watchpoint request onto hardware debug registers or architecture-specific watch facilities. `WatchpointResource` later tracks constituent logical watchpoints.

## Risks
The fallback assumes power-of-two regions up to address-byte size, which may not match all hardware. Large ARM MASK regions can cause false positives, and the algorithm explicitly limits one-region expansion to reduce that risk. Address arithmetic can be sensitive near address-space wraparound. Splitting may require more hardware resources than the target has.

## Test/Build Signals
This file is in `lldbBreakpoint`. Unit-style tests should cover zero size, aligned single-region requests, unaligned requests, requests crossing alignment boundaries, requests larger than maximum size, ARM MASK behavior, and architecture address-byte-size variation.
