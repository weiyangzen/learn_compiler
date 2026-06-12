# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/DebugTypeGenerator.cpp

## Purpose
`DebugTypeGenerator.cpp` implements conversion from FIR/MLIR types to LLVM dialect debug-info type attributes. It builds DWARF metadata for scalars, arrays, descriptors, character strings, vectors, records, tuples, procedure pointers, references, boxes, and pointer-like Fortran entities.

## Important APIs/Data Structures
- `DebugTypeGenerator` stores module, symbol table, data layout, kind mapping, LLVM type converter, descriptor field offsets, and a `DerivedTypeCache`.
- `DerivedTypeCache` manages recursive derived-type metadata, including placeholders whose validity depends on nesting depth.
- `convertType` is the main dispatcher for all supported type families.
- `convertBoxedSequenceType`, `convertSequenceType`, `convertCharacterType`, `convertRecordType`, and `convertPointerLikeType` are the central conversion helpers.
- `generateArtificialVariable` emits `llvm.dbg.value` metadata for dynamic bounds, lengths, or shapes represented by MLIR values.

## Control Flow
The constructor computes descriptor field offsets and sizes from the module data layout. Type conversion starts in `convertType`, which dispatches by MLIR/FIR type. Scalar types produce `DIBasicTypeAttr`; sequences produce `DICompositeTypeAttr` arrays with subranges; boxed arrays produce descriptor-based DWARF expressions for data location, rank, allocation/association status, extents, lower bounds, and strides. Record and tuple conversion recursively visits members, computes byte offsets and alignment, and uses `DerivedTypeCache` to handle cycles. Character conversion emits `DIStringTypeAttr`, with descriptor expressions or artificial length variables when needed. Pointer-like and box types choose either descriptor-aware array/string metadata or pointer metadata.

## Dependencies
The implementation depends on `DebugTypeGenerator.h`, FIR descriptor models, FIR type and support utilities, `NameUniquer`, MLIR LLVM debug attribute APIs, `mlir::DataLayout`, LLVM DWARF constants, `fir::LLVMTypeConverter`, and symbol-table lookup of `fir::TypeInfoOp`.

## Integration Points
The generator is a helper used by debug-info lowering around `fir::cg::XDeclareOp`, not a standalone pass. It integrates with FIR codegen declarations to obtain source names, dynamic shape operands, type parameters, and lower-bound shifts. It uses module-level `TypeInfoOp` data to recover derived-type source lines and component lower bounds.

## Risks
Descriptor DWARF expressions are tightly coupled to runtime descriptor layout constants and the active data layout. Recursive derived type caching is intentionally subtle: caching too broadly can emit invalid self references, while caching too little can cause severe compile-time cost. Unsupported types silently become placeholder integer metadata. Several paths depend on dynamic values being operands of the declaration operation so artificial variable names can be derived.

## Test/Build Signals
Tests should inspect emitted debug metadata for scalar kinds, assumed-shape and assumed-rank arrays, allocatable/pointer arrays, character lengths, recursive derived types, tuple fields, vector types, and procedure pointers. Build signals include successful compilation with debug info enabled and debugger-facing checks for lower bounds, extents, string lengths, and recursive type display.
