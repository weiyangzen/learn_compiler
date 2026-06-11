# Research: sources/llvm-project/llvm/lib/IR/VectorTypeUtils.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/VectorTypeUtils.cpp`
Purpose: helper utilities for transforming between scalar-struct and vector-struct forms.

Important symbols/configuration:
- `toVectorizedStructTy`: converts unpacked literal scalar struct to same-shape vector struct for a given `ElementCount`.
- `toScalarizedStructTy`: converts unpacked literal vector struct back to scalar element types.
- `isVectorizedStructTy`: checks unpacked literal structs whose elements are all vectors with matching `ElementCount`.
- `canVectorizeStructTy`: checks unpacked literal structs whose scalar elements are legal vector element types.

Dependencies:
- `VectorType::get`, `StructType::get`, `isUnpackedStructLiteral`, and `map_to_vector`.

Integration role:
- Shared utility for vector ABI and vectorization-related code that needs consistent struct-lane lifting/lowering.

Risks:
- Only supports unpacked literal structs; named, packed, opaque, or empty structs are rejected or treated as non-vectorizable.
- Assumes element-wise vectorization is valid solely from type legality, not semantic layout conventions beyond literal unpacked form.

Study notes:
- Small file, but it encodes a specific policy: “vectorizable struct” means structural element-wise lifting with uniform lane count.
