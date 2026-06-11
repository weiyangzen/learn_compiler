# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenTBAA.h

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenTBAA.h`
- Purpose: declares the TBAA access model (`TBAAAccessKind`, `TBAAAccessInfo`) and the `CodeGenTBAA` service class that caches and generates LLVM metadata nodes.
- Important symbols/configuration: `TBAAAccessInfo` captures access kind, base type, final access type, byte offset, and size, with sentinel constructors for `MayAlias` and `Incomplete`. `CodeGenTBAA` owns metadata caches for scalar types, base types, access tags, and struct nodes plus root/char/any-pointer nodes.
- Dependencies: depends on Clang AST type abstractions, LLVM `DenseMap`, `MDBuilder`, and metadata nodes. The `llvm::DenseMapInfo<clang::CodeGen::TBAAAccessInfo>` specialization makes `TBAAAccessInfo` usable as a key.
- Integration role: provides the stable API used elsewhere in CodeGen: `getTypeInfo`, `getAccessInfo`, `getVTablePtrAccessInfo`, `getTBAAStructInfo`, `getAccessTagInfo`, and merge helpers for casts/conditionals/memory transfers.
- Risks: key correctness depends on the `DenseMapInfo` sentinel encoding remaining distinct from real `TBAAAccessKind` values. `TBAAAccessInfo` equality/hash include raw metadata pointers, so node uniquing strategy matters for cache stability.
- Study notes: this header is mostly about data shape. The merge helpers are semantically important because later IR generation uses them when composing alias info across expressions.
