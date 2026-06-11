# Research: sources/llvm-project/llvm/include/llvm/ADT/MapVector.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/MapVector.h`
- Purpose: deterministic insertion-order map backed by a vector of `(Key, Value)` pairs plus a map from key to vector index.
- Key pieces: template parameters allow custom `MapType` and `VectorType`; `try_emplace_impl` runs in a “small mode” when `N != 0` and `Map.empty()`, then upgrades with `makeBig()` once the vector exceeds `N`; provides ordered iteration, `keys()`, `values()`, `insert_or_assign`, `takeVector()`, and linear-time erase/remove helpers.
- Dependencies / role / risks: depends on `DenseMap`, `SmallVector`, and LLVM range helpers; frequently useful when pass determinism matters more than pure map performance. Risks: key storage is duplicated, `erase(iterator)` is intentionally linear due to index repair, lookup-on-miss default-constructs a `ValueT` copy, and “small mode” behavior hinges on `Map.empty()` rather than a separate flag.
