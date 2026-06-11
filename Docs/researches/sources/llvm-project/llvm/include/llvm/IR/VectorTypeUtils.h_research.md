# Research: sources/llvm-project/llvm/include/llvm/IR/VectorTypeUtils.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/VectorTypeUtils.h`
- Purpose: small utility layer for converting between scalar, vector, and vectorized-struct IR types.
- Important symbols: `toVectorTy`, `toVectorizedStructTy`, `toScalarizedStructTy`, `isVectorizedStructTy`, `canVectorizeStructTy`, `toVectorizedTy`, `toScalarizedTy`, `isVectorizedTy`, `canVectorizeTy`, `getContainedTypes`, `getVectorizedTypeVF`, `isUnpackedStructLiteral`.
- Dependencies/integration: depends on `DerivedTypes.h` and `ElementCount`; supports generic vectorization code that must handle both plain scalar/vector types and literal struct aggregates.
- Risks/study notes: struct support is intentionally narrow: only unpacked literal structs are valid; `toVectorTy` leaves `void`, `metadata`, and scalar EC unchanged; the header explicitly warns that a “vectorized struct” does not imply legal load/store interleaving behavior.
