# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/DebugTypeGenerator.h

## Purpose
`DebugTypeGenerator.h` declares the FIR-to-LLVM-debug type conversion helper and its recursion-aware cache. It is the public interface used by transform/codegen code that needs `mlir::LLVM::DITypeAttr` for FIR values and declarations.

## Important APIs/Data Structures
- `DerivedTypeCache` exposes `lookup`, `startTranslating`, `finalize`, `preComponentVisitUpdate`, and `postComponentVisitUpdate`.
- `DerivedTypeCache::ActiveLevels` records derived-type nesting depths involved in recursive references.
- `DebugTypeGenerator` exposes a constructor taking `mlir::ModuleOp`, `mlir::SymbolTable *`, and `mlir::DataLayout`, plus `convertType`.
- Private conversion helpers cover records, tuples, sequences, vectors, boxed sequences, characters, pointer-like types, artificial variables, and field size/alignment queries.
- Descriptor layout members such as `dimsSize`, `dimsOffset`, `ptrSize`, `lenOffset`, `rankOffset`, and `rankSize` are stored for DWARF expression construction.
- `getLineFromLoc` extracts a source line from `FileLineColLoc`, defaulting to line 1.

## Control Flow
The header defines the shape of the conversion workflow: callers create one `DebugTypeGenerator` for a module/data layout and call `convertType` with the type, file, scope, and optional `fir::cg::XDeclareOp`. The implementation then dispatches to private helpers while using `DerivedTypeCache` around derived type traversal. Component visits update active recursion state before and after member conversion, and finalization decides whether a completed type can stay cached globally or must be invalidated when leaving a recursive context.

## Dependencies
The declarations depend on FIR codegen type conversion, FIRCG `XDeclareOp`, FIR type/support APIs, Fortran kind mapping, data-layout support, MLIR LLVM debug attributes, and LLVM debug utilities.

## Integration Points
The class is included by `DebugTypeGenerator.cpp` and by codegen/debug transforms that need a reusable type metadata generator. The `fir::cg::XDeclareOp` parameter connects type metadata with declaration-specific runtime values such as shape, shift, and type parameters.

## Risks
The cache API carries non-obvious invariants about recursive debug metadata validity. Any new conversion helper for derived or aggregate types must call pre/post component update hooks consistently or it can either reuse invalid placeholders or lose important caching. The public `convertType` API permits a null declaration op, so helpers must keep handling declaration-dependent metadata conditionally.

## Test/Build Signals
Build signals are header consumers compiling cleanly against the declared API and debug-info tests covering recursive derived types. Tests that stress nested recursive records are especially important because they validate the active-level cache contract described in the header comments.
