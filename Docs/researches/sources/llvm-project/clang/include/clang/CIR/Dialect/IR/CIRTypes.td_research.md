# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRTypes.td

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRTypes.td`
Purpose: declarative source of the CIR type system. Important symbols: `CIR_Type` base; concrete types like `CIR_IntType`, float family, `CIR_PointerType`, `CIR_RecordType`, `CIR_FuncType`, vector/array/member-pointer/vptr/EH token types; custom builders, assembly formats, interface declarations, and verifier hooks. Dependencies: CIR dialect/type-constraint/interface TD files, MLIR attr/type/data-layout TD support. Integration role: generates the C++ type classes used throughout CIR parsing, verification, data layout, ABI lowering, and dialect printing. Risks/study notes: several types carry nontrivial invariants here rather than in visible C++: pointer builders normalize default address spaces, function types map `!cir.void` to MLIR’s empty-result convention, record types are mutable/identified-by-name-or-body, and vector legality is restricted by `CIR_VectorElementType`.
