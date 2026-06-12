# Research: sources/llvm-project/bolt/include/bolt/Utils/NameResolver.h

## Purpose

`NameResolver.h` defines a small helper for deduplicating symbol/function names while retaining a reversible relationship to the original name. BOLT uses it when object files contain duplicate symbols or when generated names must be unique.

## Important APIs and Data Structures

- `NameResolver` stores duplicate counters in `StringMap<uint64_t> Counters`.
- `Sep` is the separator character `/`, assumed absent from native names passed to `uniquify()`.
- `getUniquifiedNameCount()` returns how many unique variants have been registered.
- `getUniqueName(Name, ID)` formats `Name/ID`.
- `uniquify(Name)` increments the counter and returns the next unique name.
- `restore(Name)` strips a uniquification suffix.
- `append(UniqueName, Suffix)` appends to the original part while preserving the `/ID` suffix.
- `dropNumNames()` strips a `(*...)` suffix used in printed function-name lists.

## Control Flow

Clients call `uniquify()` whenever a duplicate native name is encountered. The resolver increments its per-name counter and returns a deterministic unique string. Later code can recover the original portion with `restore()` or transform the original portion with `append()` while retaining the uniquifier.

## Dependencies

The header depends on LLVM `StringMap`, `StringRef`, and `Twine`.

## Integration Points

`RewriteInstance` and `MachORewriteInstance` keep a `NameResolver` for symbol discovery and rewrite naming. `BinaryContext` and symbol-registration code consume the resulting unique names through `MCContext`.

## Risks

The separator must not appear in native input names; otherwise `restore()` and `append()` can misparse. `append()` assumes the name is already uniquified and split by `Sep`. Counters are local to one resolver instance, so separate resolvers do not coordinate global uniqueness.

## Test and Build Signals

Build signals include successful use with LLVM string utilities. Behavioral signals include deterministic duplicate numbering, correct original-name restoration, preserved suffix ids after `append()`, and no symbol collisions in binaries with duplicate source names.
