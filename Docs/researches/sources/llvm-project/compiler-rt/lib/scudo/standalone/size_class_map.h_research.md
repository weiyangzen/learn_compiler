# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/size_class_map.h

## Purpose
`size_class_map.h` maps allocation sizes to allocator size classes and back. It provides both formula-based and table-based mappings plus platform-specific class configurations.

## Important APIs and Data Structures
`scaledLog2` computes a scaled logarithmic index for larger classes. `SizeClassMapBase` supplies `getMaxCachedHint`. `FixedSizeClassMap<Config>` derives classes from template parameters such as min, mid, max size logs, number of significant bits, cache hints, and size delta. `TableSizeClassMap<Config>` uses explicit `Classes[]`, a constexpr lookup table, and a constexpr least-significant-bit table with optional compressed encoding. Configurations include default, Fuchsia, Android, and Trusty maps. Utility functions `printMap` and `validateMap` inspect and validate mappings.

## Control Flow
Class lookup first handles the smallest class, applies `SizeDelta`, and then either computes a rounded fixed class ID or indexes the precomputed table. Reverse lookup returns the configured class size. Validation checks monotonicity, boundary mappings, and optionally every size up to `MaxSize`.

## Dependencies
The file depends on chunk header sizing for size deltas, common bit/math helpers, and `ScopedString` for map printing.

## Integration Points
Primary allocators use the map to define `NumClasses`, `BatchClassId`, `MaxSize`, class sizes, class IDs, and cache hints. Local caches use `MaxNumCachedHint` and `getMaxCachedHint` to size per-class arrays.

## Risks
Mapping errors cause allocator overflows or under-sized allocations. Table maps rely on constexpr class arrays being sorted and compatible with the generated table. `BatchClassId` is class zero and must not be treated like a normal allocation size.

## Test and Build Signals
Dedicated size-class-map tests and allocator configuration tests validate mapping behavior and platform configs. Compile-time `static_assert`s enforce class count limits and Android compressed LSB expectations on 64-bit Clang builds.
