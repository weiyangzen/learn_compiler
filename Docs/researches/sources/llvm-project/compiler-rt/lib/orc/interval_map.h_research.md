# Research: sources/llvm-project/compiler-rt/lib/orc/interval_map.h

## Purpose

`interval_map.h` implements a lightweight sorted interval map with optional adjacent-interval coalescing. It is used where the ORC runtime needs address-range lookup without depending on LLVM ADT.

## Important APIs and Data Structures

Types include `IntervalCoalescing`, `IntervalMapBase<KeyT, ValT>`, and `IntervalMap<KeyT, ValT, IntervalCoalescing::{Enabled,Disabled}>`. Important methods are `empty`, `clear`, iterators, `find`, `lookup`, `erase`, and `insert`.

## Control Flow

Intervals are stored as `(start,end)` keys in a `std::map` with transparent comparison against a point key. `find` rejects keys outside the global covered range, finds the preceding interval, and checks whether the point is before that interval's end. `erase` removes a subrange contained inside one existing interval and splits left/right fragments as needed. Coalescing insertion merges adjacent intervals with equal values.

## Dependencies

The header depends on `adt.h`, assertions, `std::map`, move semantics, and equality comparison for values when coalescing is enabled.

## Integration Points

`macho_platform.cpp` uses the non-coalescing map for dynamic unwind-section lookup by address. `interval_set.h` builds a set abstraction on top of this map.

## Risks

Inserted intervals are assumed not to conflict; the implementation does not comprehensively validate overlap. `erase` asserts the removed range is contained in one interval. Coalescing requires `ValT` equality, while disabled coalescing is needed for non-comparable values.

## Test and Build Signals

Build signals are successful template instantiation for pointer keys and custom values. Test signals come from interval-map unit tests covering find, lookup, insertion, coalescing, and split erasure.
