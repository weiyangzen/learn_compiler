# Research: sources/llvm-project/clang-tools-extra/clangd/index/Symbol.cpp

## Purpose
This file implements basic formatting, quality scoring, lookup, ownership, and freeze behavior for `Symbol` and `SymbolSlab`.

## Important APIs/Data Structures
It defines stream operators for `Symbol::SymbolFlag`, `Symbol`, and `SymbolSlab`, `quality(const Symbol&)`, `SymbolSlab::find()`, `SymbolSlab::Builder::insert()`, and `Builder::build()`.

## Control Flow
`quality()` returns `1` for symbols with fewer than three references and otherwise uses `log(References)`. The builder deep-copies a symbol's strings into an arena through `visitStrings()`, overwrites by `SymbolID`, and freezes by sorting symbols by ID into a vector for binary search.

## Dependencies
It depends on `Symbol.h`, LLVM sort/partition utilities available through included headers, and `<cmath>`.

## Integration Points
`SymbolSlab` is the core immutable storage unit used by collectors, file indexes, serialization, `MemIndex`, `Dex`, and merge operations. `quality()` feeds fuzzy ranking in `MemIndex`.

## Risks
`Symbol` fields are shallow references until copied into a slab. Adding new string fields requires updating `visitStrings()` in the header and merge/serialization logic elsewhere, as the header comment warns.

## Test/Build Signals
Tests should cover overwrite semantics, sorted lookup, owned string lifetime, quality thresholds, stream formatting, and slab byte estimates.
