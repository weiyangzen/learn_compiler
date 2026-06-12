# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/mem_map_fuchsia.h

## Purpose
`mem_map_fuchsia.h` declares the Fuchsia `MemMapBase` and `ReservedMemory` implementations.

## Important APIs/data structures
`MemMapFuchsia` tracks `MapAddr`, `WindowBase`, `WindowSize`, and a `zx_handle_t Vmo`. It declares mapping, unmapping, remapping, permission, release, resident-page, base, and capacity implementations. `ReservedMemoryFuchsia` tracks `Base` and `Capacity` and dispatches subranges to `MemMapFuchsia`.

## Control flow
The private `MemMapFuchsia(uptr Base, uptr Capacity)` constructor is reserved for `ReservedMemoryFuchsia::dispatch`. Normal users go through the base class public API.

## Dependencies
It includes `mem_map_base.h` and, under `SCUDO_FUCHSIA`, Zircon types.

## Integration points
`mem_map.h` aliases this backend on Fuchsia. Allocator components use it through `MemMapT`/`ReservedMemoryT`.

## Risks
The distinction between full VMO address (`MapAddr`) and active window (`WindowBase`/`WindowSize`) must stay coherent across partial unmaps. Incorrect friend/constructor use could bypass reserved-memory assumptions.

## Test/build signals
Fuchsia compilation and CRTP interface checks catch signature drift. Runtime mapping tests should verify base/capacity changes after partial unmaps.
