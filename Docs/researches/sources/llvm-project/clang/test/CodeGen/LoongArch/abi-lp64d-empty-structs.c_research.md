# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-structs.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-structs.c`
- Purpose: checks LoongArch LP64D ABI treatment of empty structs and arrays of empties in C versus C++, especially during flattening for FAR eligibility.
- Important symbols/integration: `empty`, `s1`-`s16`, dual `CHECK-C`/`CHECK-CXX` expectations, and comments documenting observed GCC-compatible but sparsely specified behavior. Risk: high ABI subtlety; the C++ exception for nonzero-length arrays of empty structs is the main study point.
