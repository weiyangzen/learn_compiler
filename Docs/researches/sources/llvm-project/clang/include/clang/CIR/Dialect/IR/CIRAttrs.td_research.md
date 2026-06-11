# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRAttrs.td

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRAttrs.td`
- Purpose: the main TableGen specification for CIR dialect attributes, including constants, ABI metadata, C++ metadata, address spaces, RTTI/vtables, annotations, and AST wrappers.
- Important symbols/config: base classes `CIR_Attr`, `CIR_ValueLikeAttr`, `CIR_TypedAttr`, `CIR_UnitAttr`; core attrs like `CIR_BoolAttr`, `CIR_IntAttr`, `CIR_FPAttr`, `CIR_ConstArrayAttr`, `CIR_GlobalViewAttr`, `CIR_MethodAttr`, `CIR_RecordLayoutAttr`, `CIR_DynamicCastInfoAttr`, `CIR_LangAddressSpaceAttr`, `CIR_TypeInfoAttr`, `CIR_CXX*Attr`, `CIR_BitfieldInfoAttr`, `CIR_AnnotationAttr`. Several attrs enable verifiers, custom assembly, or `hasAttrToValueLowering`.
- Dependencies: MLIR builtin/ptr attribute interfaces, CIR dialect/enums/constraints, AST attribute interfaces, and included `CIRCUDAAttrs.td`.
- Integration role: primary schema for generated CIR attribute classes, parsers/printers, verification hooks, and some lowering-dispatch metadata used by DirectToLLVM.
- Risks: this file mixes many domains: IR constants, ABI metadata, frontend-origin AST wrappers, target/CUDA metadata, and C++ ABI constructs. Incorrect `canHaveIllegalCXXABIType` or `hasAttrToValueLowering` settings could break lowering legality or bypass required transforms. Custom assembly attrs require matching handwritten parser/printer code.
- Study notes: read the base classes first, then group attrs by role: constant/value attrs, C++ ABI attrs, address-space attrs, module/function metadata, AST wrappers.
