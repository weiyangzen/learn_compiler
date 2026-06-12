# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/mem_map_base.h

## Purpose
`mem_map_base.h` defines CRTP base classes for Scudo’s platform-independent memory mapping API.

## Important APIs/data structures
`MemMapBase<Derived>` exposes `map`, `unmap`, `remap`, `setMemoryPermission`, `releasePagesToOS`, `releaseAndZeroPagesToOS`, `getResidentPages`, `getBase`, `getCapacity`, and `isAllocated`. `ReservedMemory<Derived, MemMapTy>` exposes `create`, `release`, `dispatch`, `getBase`, `getCapacity`, and `isCreated`.

## Control flow
Public methods assert state and range invariants, then dispatch to derived `*Impl` methods via CRTP. `unmap` only permits full unmap or edge trimming so the remaining range stays contiguous.

## Dependencies
It depends on `common.h` for checks, types, and map flags.

## Integration points
`MemMapLinux`, `MemMapFuchsia`, and `MemMapDefault` derive from this base. Allocator components rely on this uniform API to reserve address ranges, commit pages, protect pages, and release physical pages.

## Risks
The base enforces invariants only through debug checks in many builds. Derived classes must implement every expected `Impl` correctly; otherwise the CRTP call surface fails at compile time or, worse, violates range semantics at runtime.

## Test/build signals
Compilation of each derived backend validates the CRTP interface. Mapping tests should exercise full unmap, front/back trimming, remap inside reserved ranges, permission changes, and resident-page queries.
