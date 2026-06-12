# Research: sources/llvm-project/flang-rt/lib/runtime/unit-map.cpp

## Purpose

`unit-map.cpp` implements the mutable operations of `UnitMap`, the runtime hash table that maps Fortran external unit numbers and file names to `ExternalFileUnit` instances. It also manages negative `NEWUNIT=` allocation and safe close/destroy sequencing.

## Important APIs/Data Structures

- `UnitMap::Initialize` initializes the recyclable negative-unit pool.
- `UnitMap::NewUnit` allocates a fresh negative unit number for `NEWUNIT=`.
- `UnitMap::LookUpForClose` removes a unit from active buckets and moves it to the closing list.
- `UnitMap::DestroyClosed` finalizes and frees a unit after close processing.
- `UnitMap::CloseAll` removes and closes every active unit.
- `UnitMap::FlushAll` flushes all active units.
- `UnitMap::Find(path, pathLen)` performs name-based lookup for `INQUIRE(FILE=...)`.
- `UnitMap::Create` allocates a new chain node and inserts it into a bucket.

## Control Flow

Initialization seeds `freeNewUnits_` with values greater than one so that externally visible `NEWUNIT=` numbers become negative and never equal `-1`.

`NewUnit` locks the map, initializes the pool, pops a recyclable number or uses an emergency monotonic fallback, negates it, and creates an active unit.

`LookUpForClose` locks the map, unlinks a matching unit from its hash bucket, pushes it onto `closing_`, and returns the unit pointer. `DestroyClosed` later finds that unit on `closing_`, recycles negative unit numbers in the managed range, unlinks it, destroys the `ExternalFileUnit`, and frees the chain memory outside the lock.

`CloseAll` drains all buckets under lock into a local list, then closes/destroys units without holding the map lock. `FlushAll` keeps the lock while iterating active units and flushing output.

## Dependencies

- `unit-map.h` defines `UnitMap`, `Chain`, bucket counts, locks, and free-unit state.
- `ExternalFileUnit` supplies `CloseUnit`, `FlushOutput`, path accessors, and unit number access.
- `flang/Common/optional.h` and `FastIntSet` support negative-unit allocation.
- Runtime memory helpers allocate and free chain nodes.

## Integration Points

- OPEN with `NEWUNIT=` calls `NewUnit`; ordinary OPEN/lookup paths use `LookUpOrCreate` from the header.
- CLOSE uses `LookUpForClose` and `DestroyClosed` to prevent races with simultaneous lookup.
- STOP/END cleanup uses `CloseAll`; flush operations use `FlushAll`.
- `INQUIRE(FILE=...)` can use name-based lookup to locate an already-open external unit.

## Risks

- `FlushAll` holds the unit-map lock while flushing each unit; if flushing re-enters unit-map operations, deadlock would be possible.
- Name lookup is O(number of open units) and compares raw path bytes without normalization.
- Emergency negative unit numbers are not recycled.
- Correct ownership relies on the `OwningPtr` swap pattern where a node temporarily points to itself during insertion/removal.

## Test/Build Signals

- Tests should cover lookup/create, close removal, destroy/recycle of negative units, emergency allocation exhaustion, close-all cleanup, and name lookup.
- Concurrency tests should stress lookup and close sequencing under the map lock.
- I/O integration tests should verify STOP/END closes all units via this path.
