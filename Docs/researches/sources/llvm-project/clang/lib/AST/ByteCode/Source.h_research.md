# Research: sources/llvm-project/clang/lib/AST/ByteCode/Source.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Source.h`
Defines `CodePtr`, `SourceInfo`, and the abstract `SourceMapper` interface. `CodePtr` is the bytecode cursor with aligned native-endian reads; `SourceInfo` is a compact tagged union over `Decl*` and `Stmt*`.

Important symbols are `CodePtr::read<T>`, arithmetic/comparison operators, `SourceInfo::asExpr/asStmt/asDecl`, and `SourceMapper::getSource`. Dependencies include `PrimType` for alignment helpers, AST statements/decls, LLVM `PointerUnion`, and LLVM endianness utilities.

Integration role: this header is the low-level contract between emitted bytecode and source-aware runtime diagnostics. Risks/study notes: bytecode decoding is native-endian and alignment-sensitive, so it is not a cross-platform serialized format; invalid `CodePtr` use is mostly defended by asserts.
