# Research: sources/llvm-project/flang-rt/lib/runtime/unit-map.h

## Purpose

`unit-map.h` declares `UnitMap`, the thread-protected hash table that owns active `ExternalFileUnit` instances and maps them by Fortran unit number. It also declares lookup-by-path and negative `NEWUNIT=` support.

## Important APIs/Data Structures

- `UnitMap` owns `bucket_[1031]`, a prime-sized array of forward-linked chains.
- `Chain` embeds an `ExternalFileUnit` and an owning pointer to the next chain node.
- `LookUp(int)` finds an active unit.
- `LookUpOrCreate(int, Terminator, bool &wasExtant)` finds or creates nonnegative units.
- `LookUp(const char *path, std::size_t pathLen)` finds a unit by open path.
- `NewUnit`, `LookUpForClose`, `DestroyClosed`, `CloseAll`, and `FlushAll` are implemented in `unit-map.cpp`.
- `freeNewUnits_` and `emergencyNewUnit_` manage negative `NEWUNIT=` values.

## Control Flow

Inline lookup APIs take `lock_` through `CriticalSection`, then delegate to `Find`. `Find(int)` hashes the absolute unit number, scans the bucket chain, moves a found non-head node to the front, and returns the embedded unit pointer.

`LookUpOrCreate` marks whether a unit was extant and creates only for nonnegative unit numbers. Negative creation is reserved for `NewUnit`.

Private helpers `Initialize`, `Find(path)`, and `Create` implement pool initialization, name lookup, and node allocation in the `.cpp` file.

## Dependencies

- `unit.h` defines `ExternalFileUnit` and related I/O state.
- Runtime `Lock`, `CriticalSection`, memory ownership helpers, and `Terminator` support synchronization and allocation.
- `flang/Common/fast-int-set.h` provides compact recyclable integer storage for `NEWUNIT=`.
- `<cstdlib>` provides `std::abs` for hashing.

## Integration Points

- The map is the ownership boundary for external units used by Fortran I/O statements.
- Unit lookup is used by OPEN, READ, WRITE, CLOSE, FLUSH, INQUIRE, STOP cleanup, and default unit setup.
- The close path uses the `closing_` list to remove a unit from active lookup before the close operation is fully destroyed.

## Risks

- Returning raw `ExternalFileUnit *` after releasing the map lock requires higher-level unit locking/lifetime rules to prevent races.
- Hashing `std::abs(n)` can be problematic for the most negative `int`.
- `LookUpOrCreate` refuses negative numbers except through `NewUnit`; callers must distinguish user unit numbers from allocated `NEWUNIT=` values.
- Header inline logic manipulates ownership pointers in a non-obvious move-to-front pattern that needs careful maintenance.

## Test/Build Signals

- Tests should validate hash lookup, move-to-front behavior, negative unit allocation policy, and refusal to create arbitrary negative units.
- Concurrency tests should combine repeated lookups with close/destroy operations.
- Static analysis should pay attention to raw pointer lifetimes returned from locked regions.
