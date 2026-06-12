# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/mem_map_linux.h

## Purpose
`mem_map_linux.h` declares the Linux memory-map and reserved-memory classes implementing Scudo’s CRTP memory-map API.

## Important APIs/data structures
`MemMapLinux` stores `MapBase` and `MapCapacity`, and declares implementations for map, unmap, remap, permission change, release, resident-page query, and base/capacity access. `ReservedMemoryLinux` stores a reserved base/capacity and can create, release, and dispatch subranges.

## Control flow
The header has no runtime flow beyond simple accessors. `ReservedMemoryLinux::dispatchImpl` returns a `MemMapLinux` over the selected address range without immediately remapping it.

## Dependencies
It is gated by `SCUDO_LINUX`, and includes `common.h` and `mem_map_base.h`.

## Integration points
`mem_map.h` selects `ReservedMemoryLinux` as the Linux backend, making `MemMapLinux` the allocator-wide `MemMapT`.

## Risks
Because state is only base and capacity, correctness depends on callers and implementation methods preserving contiguous-range invariants. Dispatching a subrange transfers responsibility to the returned map wrapper.

## Test/build signals
Linux compilation validates CRTP signatures. Runtime tests should verify base/capacity updates, reserved dispatch, partial unmap, and resident-page counting.
