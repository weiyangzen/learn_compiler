# Research: sources/llvm-project/llvm/lib/IR/DataLayout.cpp

Source group: `group-006348-291164f5ff06`
Grouped report: `Docs/researches/groups/group-006348-291164f5ff06_research.md`

## `sources/llvm-project/llvm/lib/IR/DataLayout.cpp`
- Purpose: implements LLVM IR data layout semantics: parsing layout strings, caching `StructLayout`, and answering size/alignment/indexing questions used by IR construction and analysis.
- Important symbols:
  - `StructLayout`: computes member offsets, padding, aggregate size, and max alignment for a concrete `StructType`.
  - `StructLayoutMap`: lazy cache keyed by `StructType*`, manually owning placement-new allocations.
  - `DataLayout::{PrimitiveSpec, PointerSpec}`: per-integer/float/vector/pointer ABI and preferred alignment records.
  - Parsing helpers: `parsePrimitiveSpec`, `parseAggregateSpec`, `parsePointerSpec`, `parseSpecification`, `parseLayoutString`.
  - Query helpers: `getAlignment`, `getTypeAllocSize`, `getStructLayout`, `getIndexedOffsetInType`, `getGEPIndexForOffset`, `getGEPIndicesForOffset`, `getPreferredAlign`.
- Configuration and format handling:
  - Seeds default integer/float specs plus AS0 pointer spec in the default constructor.
  - Accepts layout fragments for endianness, native ints, stack alignment, mangling, address spaces, vector alignment mode, aggregate alignment, and pointer properties including unstable/external/null-value flags.
  - Non-integral address spaces are applied after full parse by rewriting pointer specs.
- Dependencies:
  - Heavy use of IR type/value classes (`Type`, `StructType`, `PointerType`, `ArrayType`, `VectorType`, `GlobalVariable`).
  - Uses `TypeSize`/`Align`/`APInt` and math helpers like `alignTo`, `PowerOf2Ceil`, `divideCeil`.
  - GEP offset logic depends on `GetElementPtrTypeIterator`.
- Integration role:
  - This is the IR-layer ABI oracle: passes and utilities consult it for allocation sizes, ABI/preferred alignment, pointer/index integer types, and constant GEP offset decomposition.
  - `getPreferredAlign(const GlobalVariable *)` bridges pure type layout with global-object placement policy.
- Risks and edge cases:
  - `StructLayout` explicitly assumes current scalable-struct support is limited to homogeneous scalable vectors; comments note this must change if arbitrary scalable members are allowed.
  - `getElementContainingOffset` is invalid for scalable structs and asserts accordingly.
  - `getGEPIndexForOffset` deliberately refuses vector GEP decomposition because semantics are known-problematic.
  - Equality ignores `StringRepresentation`, so textual layouts can differ while semantic layouts compare equal.
  - Layout cache ownership is manual (`safe_malloc` + placement new + `free`), so lifetime correctness depends on destructor paths.
- Study notes:
  - Integer alignment lookup intentionally rounds up to the next larger known integer spec, or falls back to the largest known one.
  - Struct allocation size is computed twice conceptually: `StructLayout` computes raw padded size, then `getTypeAllocSize` may re-align unpacked structs to aggregate ABI alignment again.
  - Pointer specs are sorted by address space and looked up with `lower_bound`; AS0 is always the fallback/default.
