# Research: sources/llvm-project/lldb/source/Expression/IRMemoryMap.cpp

## Purpose

`IRMemoryMap.cpp` manages expression-evaluation allocations that may live only in LLDB host memory, only in the inferior process, or mirrored in both. It gives the expression engine a uniform address space for materialized variables, interpreter stack memory, JIT data, and scalar/pointer reads and writes.

## Important APIs and Data Structures

- `IRMemoryMap::Malloc()`, `Free()`, and `Leak()` allocate, release, or intentionally retain expression memory.
- `FindSpace()`, `FindAllocation()`, `IntersectsAllocation()`, and `AllocationsIntersect()` choose and query mapped ranges.
- `Allocation` records the raw process allocation, aligned process start, size, permissions, alignment, policy, leak flag, and optional host `DataBufferHeap`.
- Read/write helpers include `WriteMemory()`, `ReadMemory()`, `WriteScalarToMemory()`, `ReadScalarFromMemory()`, `WritePointerToMemory()`, `ReadPointerFromMemory()`, `GetAllocSize()`, and `GetMemoryData()`.

## Control Flow

Construction captures weak target and process references. Destruction walks outstanding allocations, freeing anything not marked leaked. `Malloc()` rounds requested size for alignment, chooses a policy, allocates in the process when required and possible, or falls back to host-only space for mirror allocations when the process cannot JIT. It records the aligned address as the public allocation key and optionally zeroes the requested byte range.

Reads and writes first check whether the requested address range belongs to a known allocation. Unknown ranges are delegated to the live `Process`, or for reads to the `Target` when no process exists. Host-only allocations operate on the local buffer, mirror allocations update or refresh the local buffer and process memory, and process-only allocations forward directly to the process. Scalar and pointer helpers layer byte-order and address-size conversion on top of raw memory.

## Dependencies

The implementation depends on `Target`, `Process`, `MemoryRegionInfo`, target architecture byte order/address size, `DataBufferHeap`, `DataExtractor`, `Scalar`, `Status`, `LLDBLog::Expressions`, LLVM alignment helpers, and process APIs for allocation, deallocation, memory-region queries, and address fixing.

## Integration Points

`IRExecutionUnit` uses `IRMemoryMap` to back expression code and data. `LLVMUserExpression` allocates materialized structs and interpreter stack frames through it. `Materializer` reads and writes persistent variables, frame variables, result variables, symbols, and registers through this map. The interpreter calls into `IRExecutionUnit` memory APIs that ultimately use the same allocation model.

## Risks

Host-only addresses are guessed when the process cannot allocate memory, so `FindSpace()` must avoid colliding with real target memory as much as possible. Alignment is handled by over-allocating and publishing an aligned address, which means freeing must use the saved raw allocation address. Mirror allocations can become stale if process memory changes outside LLDB before `GetMemoryData()` refreshes. `WritePointerToMemory()` must avoid target address fixing for host-only addresses while still fixing real target addresses.

## Test/Build Signals

Build signals include successful compilation against process allocation, memory region, and `DataExtractor` APIs. Runtime signals include expression tests on live JIT-capable processes, no-process or non-JIT targets, host-only IR interpreter execution, mirrored persistent variables, zeroed allocations, deallocation/leak behavior, and correct scalar/pointer endianness on 32-bit, 64-bit, little-endian, and big-endian targets.
