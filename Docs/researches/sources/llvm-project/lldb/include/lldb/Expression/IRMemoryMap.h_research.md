# Research: sources/llvm-project/lldb/include/lldb/Expression/IRMemoryMap.h

## Purpose
Defines a target-aware memory map used by expression execution to allocate, read, write, free, and sometimes leak memory in the debuggee or in host-only scratch storage.

## Important APIs/Data Structures
`IRMemoryMap`, `AllocationPolicy`, `Malloc`, `Free`, `Leak`, `WriteMemory`, `ReadMemory`, `GetAllocSize`, byte-order/address-size accessors, and the internal `Allocation`/`AllocationMap` model.

## Control Flow
A caller allocates storage with a policy describing whether process memory, mirror memory, or host-only memory is acceptable. Read/write operations locate the owning allocation, use host backing when present, and otherwise operate through the target process. `Free` releases allocations unless `Leak` has intentionally detached them.

## Dependencies
Uses `DataBufferHeap`, `UserID`, LLDB public target/process types, LLVM `Error`, and an ordered `std::map` keyed by process address.

## Integration Points
Shared by `IRExecutionUnit`, `Materializer`, and `IRInterpreter` so expression variables, argument structs, generated code, and interpreted memory accesses use one allocation model.

## Risks
Address-range intersection and allocation lookup must be exact to prevent cross-allocation reads/writes. Host-only allocations cannot satisfy code expecting process addresses. Leaked memory is intentional but can become real target memory growth if misused.

## Test/Build Signals
Tests should cover every allocation policy, overlapping ranges, byte-order/address-size queries, free/leak behavior, and read/write through both host-backed and process-backed allocations.
