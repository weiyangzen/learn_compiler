# Research: sources/llvm-project/lldb/unittests/Expression/IRMemoryMapTest.cpp

## Purpose
This file tests `IRMemoryMap::FindSpace` behavior when a live process cannot report memory regions beyond an initial mapped range, a situation modeled after targets with partially queryable address spaces such as WebAssembly.

## Important APIs/Data Structures
`NoJITProcess` derives from `Process`, reports `CanJIT=false` and `IsAlive=true`, and implements `DoGetMemoryRegionInfo` to return one readable/writable range `[0, 0x10000)` and then fail. `TestIRMemoryMap` exposes protected process weak-pointer storage through `SetProcess`. The test fixture initializes FileSystem, HostInfo, and Linux platform support.

## Control Flow
The test creates an i386 Linux platform, debugger, target, mock process, and `TestIRMemoryMap`. It injects the process and performs two host-only `Malloc` calls. Both must succeed, avoid `LLDB_INVALID_ADDRESS`, avoid the mapped first region, and not overlap each other.

## Dependencies
The file depends on `lldb/Expression/IRMemoryMap.h`, Linux platform plugin, debugger/target/process APIs, memory-region info APIs, FileSystem/HostInfo initialization, and GoogleTest with LLVM expected matchers.

## Integration Points
Expression JIT or host-backed memory allocation uses `IRMemoryMap` to find safe memory ranges. This test covers fallback behavior when target memory-region enumeration is incomplete rather than authoritative.

## Risks
The process is a simplified mock and does not model all region states or permissions. Address-space allocation behavior may be architecture-dependent, so the test pins an i386 Linux architecture and checks only broad non-overlap properties.

## Test/Build Signals
Passing tests indicate `IRMemoryMap` treats unknown higher address space as available for host-only allocations after a partial memory-region query failure and can allocate multiple distinct regions.
