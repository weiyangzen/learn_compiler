# Research: sources/llvm-project/bolt/include/bolt/Utils/NameShortener.h

## Purpose

`NameShortener.h` defines a compact name-to-id helper. It assigns stable numeric ids to names within one instance, allowing BOLT code to refer to long strings by small integers when producing compact identifiers or summaries.

## Important APIs and Data Structures

- `NameShortener` stores assigned ids in `StringMap<uint64_t> IDs`.
- `getID(StringRef Name)` inserts a name with the next id if absent and returns the existing or new id.

## Control Flow

The first call to `getID()` for a name assigns `IDs.size()` as its id. Later calls return the same id through `StringMap::insert()` without changing existing mappings. Id assignment is deterministic for a fixed insertion order.

## Dependencies

The header depends on LLVM `StringMap` and `StringRef`.

## Integration Points

This utility can be used by profile, reporting, or symbol-related code that needs short numeric references for repeated names without changing the underlying `MCContext` symbols.

## Risks

Ids are instance-local and insertion-order dependent, so they should not be treated as stable across runs unless traversal order is stable. The class does not expose reverse lookup or serialization of the mapping. It is not synchronized for concurrent mutation.

## Test and Build Signals

Build signals include successful inclusion and use of LLVM ADT containers. Behavioral signals include repeated names returning identical ids, distinct names receiving monotonically increasing ids, and deterministic output when traversal order is controlled.
