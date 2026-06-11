# Research: sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.h

Source group: `group-004892-dbd101a5e4c7`
Grouped report: `Docs/researches/groups/group-004892-dbd101a5e4c7_research.md`

## `sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.h`
- Purpose: declares `QualTypeMapper`, its caches, and conversion surface for mapping AST types into `llvm::abi::Type`.
- Important symbols/configuration: stores `ASTContext &`, `DataLayout &`, `llvm::abi::TypeBuilder`, and a `DenseMap<QualType, const llvm::abi::Type *>` cache; constructor requires a `BumpPtrAllocator` for ABI type allocation.
- Integration role: provides the reusable interface for ABI-type lowering and cache clearing, plus access to the underlying `TypeBuilder`.
- Dependencies: Clang AST/type headers, `TypeOrdering`, LLVM ABI types, `DataLayout`, `Allocator`.
- Risks: header declares helper methods not defined in the provided `.cpp`, which is a maintenance smell unless implemented elsewhere or intentionally unused. Cache keys are canonical `QualType`, so any ABI-significant information stripped before lookup must be handled manually.
- Study notes: the header makes the intended decomposition explicit: public `convertType`, private per-kind converters, and separate struct/union/C++ record helpers.
