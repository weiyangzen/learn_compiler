# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCV.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCV.td`
- Purpose: primary RISC-V intrinsic definition file for LLVM, spanning atomics, bitmanip, may-be ops, the full RVV intrinsic framework, scalar/vector crypto, several optional extensions, and inclusion of vendor extension files.
- Important symbols/configuration: `RISCVVIntrinsic` is the central metadata carrier, with `ScalarOperand`, `VLOperand`, and `IsFPIntrinsic`; `NoScalarOperand` and `NoVLOperand` are sentinel constants; a very large set of reusable classes/multiclasses (`RISCVUSLoad`, `RISCVBinaryAAX`, `RISCVReduction`, `RISCVConversionRoundingMode`, etc.) generate masked/unmasked/vector-scalar/vector-vector variants systematically.
- Dependencies: depends on core TableGen intrinsics plus trait helpers like `LLVMScalarOrSameVectorWidth`, `LLVMVectorOfBitcastsToInt`, `LLVMVectorElementType`, `LLVMMatchType`; includes vendor files `IntrinsicsRISCVXTHead.td`, `Xsf`, `XCV`, `XAndes`, `XMIPS`, which in turn reuse classes defined here.
- Integration role: this is effectively the schema for RVV IR surface area. The backend can inspect `RISCVVIntrinsic` metadata to know which operand is VL or scalar, while frontends and passes rely on the generated intrinsic IDs and exact type-polymorphic signatures.
- Risks: the vector framework is extremely metadata-sensitive. Wrong `VLOperand`, `ScalarOperand`, or masking/policy immediates will break lowering or legalization. Fault-only-first loads are intentionally modeled with weaker/default memory properties because VL is treated like a side effect; that special-case is easy to mishandle.
- Study notes: read in layers. First understand the generic RVV class taxonomy, then the multiclass generators, then the mass-produced `defm` sections. Many later extension sections are concise only because the earlier class framework encodes most semantics.
