# Research: sources/llvm-project/llvm/include/llvm/ADT/DenseMapInfoVariant.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DenseMapInfoVariant.h`
Purpose: `DenseMapInfo` specialization for `std::variant<Ts...>`. It uses alternative 0’s empty/tombstone sentinels, hashes with `(index, alternative)` via `DenseMapInfo<pair<size_t,T>>::getHashValuePiecewise`, and compares by index plus type-erased visit-based dispatch; it depends on `DenseMapInfo.h` and `<variant>`, integrating variant keys into dense hash tables. Risks/study notes: correctness assumes the first alternative has valid sentinel support, valueless variants compare equal only if both are valueless, and hashing/equality semantics are explicitly alternative-sensitive even for identical payload values of different types.
