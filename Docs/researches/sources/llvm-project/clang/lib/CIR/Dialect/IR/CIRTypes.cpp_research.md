# Research: sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRTypes.cpp

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRTypes.cpp`
- Defines CIR type parsing/printing, verification, and data-layout behavior, including record layout, integers/floats, vectors, complex numbers, function types, member-pointer-related types, and address spaces.
- Important symbols:
  - `CIRDialect::parseType`/`printType` delegate to generated type support first, then handle raw `RecordType`.
  - `RecordType` supports cyclic parse/print, named/incomplete/packed/padded/class|struct|union variants, completion after self-reference parsing, and layout queries such as `computeStructSize`, `computeStructAlignment`, and `getElementOffset`.
  - `IntType` parses `<s|u, width[, bitint]>`, validates width, and gives `_BitInt` a special alignment rule.
  - `FuncType` models single-return CIR functions, C-style “void means no result”, and variadic parameter parsing.
  - Address-space helpers (`parseAddressSpaceValue`, `printAddressSpaceValue`, `normalizeDefaultAddressSpace`, `toCIRAddressSpaceAttr`, `isMatchingAddressSpace`) map between Clang `LangAS` and CIR pointer attrs.
  - Many types implement `DataLayoutTypeInterface` methods directly.
- Dependencies include MLIR data-layout and ptr memory-space interfaces, CIR attrs/dialect/enums/details, Clang address-space utilities, and generated type/type-constraint files.
- Integration role: this file is the ABI-facing substrate of the CIR dialect. Any pass or lowering that needs size, alignment, offsets, pointer spaces, or textual types depends on these rules.
- Risks:
  - Pointer size/alignment are hardcoded to 64-bit/8-byte with explicit TODOs for address-space-sensitive layouts.
  - Several C++ ABI-sensitive types (`MethodType`, `DataMemberType`, `VPtrType`) use simplified or Itanium-only assumptions.
  - `VectorType::getABIAlignment()` derives alignment from total bit size via `NextPowerOf2`, which is a strong policy choice and worth validating against intended targets.
  - `RecordType` layout logic is local and not obviously cached; repeated queries may matter in heavy analyses.
- Study notes:
  - For ABI questions, start with `RecordType` layout helpers and `_BitInt` alignment in `IntType`.
  - For parser behavior, `RecordType::parse` is the most nuanced piece because of cyclic definitions and incomplete-type completion.
  - OpenACC/OpenMP extension files rely directly on `PointerType`, `RecordType`, `ArrayType`, `FuncType`, and scalar-type predicates defined/used here.
