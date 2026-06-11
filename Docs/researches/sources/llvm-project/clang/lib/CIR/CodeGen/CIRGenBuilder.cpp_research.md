# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuilder.cpp

Source group: `group-004856-9a84c6ddec95`
Grouped report: `Docs/researches/groups/group-004856-9a84c6ddec95_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuilder.cpp`

- **Purpose:** Implements builder-side utilities used by CIR codegen for array decay/indexing, constant creation, record constant/type assembly, address element-type rebinding, and translation between flat byte offsets and structured record/array indices.
- **Important symbols/configuration:** `maybeBuildArrayDecay` and `getArrayElement` decide between `array_to_ptrdecay`, `GetElementOp`, and `PtrStrideOp`. `getConstInt`/`getConstFP` wrap CIR constant attr creation. `computeGlobalViewIndicesFromFlatOffset` and `computeOffsetFromGlobalViewIndices` convert between low-level offsets and high-level aggregate indexing. `Address::withElementType` bitcasts a pointer while preserving alignment metadata.
- **Dependencies:** Uses CIR/MLIR types (`cir::PointerType`, `ArrayType`, `RecordType`, `IntType`, `ComplexType`), `CIRDataLayout`, `mlir::TypeSwitch`, and `MissingFeatures` guards. The offset logic depends on layout ABI size/alignment queries.
- **Integration role:** These helpers sit below higher-level emitters and provide the common primitives they need for pointer arithmetic, constant materialization, aggregate-global addressing, and safe `Address` reinterpretation. `Address::withElementType` is especially central because other files call it to retarget an address without losing alignment.
- **Risks / edge cases:** Offset decomposition through nested records/unions is layout-sensitive and assumes the supplied `offset` is valid for the given type. Negative offsets are only explicitly handled for arrays via floor-division normalization. Several code paths treat unsupported types as unreachable rather than recoverable errors.
- **Study notes:** The most nontrivial logic is the flat-offset/index conversion pair. It is worth reading these together, since they encode how CIR wants to preserve high-level aggregate paths instead of raw byte offsets.
