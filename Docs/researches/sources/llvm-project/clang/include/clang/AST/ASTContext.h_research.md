# Research: sources/llvm-project/clang/include/clang/AST/ASTContext.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTContext.h`
- Purpose: the central long-lived allocator, uniquing table, side-table manager, type factory, layout cache, declaration metadata store, and semantic utility hub for Clang ASTs.
- Important subsystems:
  - Type uniquing/folding sets for almost every `Type` subclass.
  - AST/node allocation via `llvm::BumpPtrAllocator`.
  - Caches for record layouts, type info, comments, template instantiation metadata, overridden methods, merged module definitions, SYCL kernels, ObjC implementation mappings, mangling numbers, and more.
  - Builtin/canonical type singletons (`IntTy`, `FloatTy`, `ObjCBuiltinIdTy`, etc.).
- Dependencies: nearly every major AST and basic subsystem plus many LLVM containers and support types.
- Integration role: this is the ownership and lookup backbone for the entire AST layer. Most AST nodes are allocated from it; most type construction, canonicalization, layout, compatibility, and language-specific helper queries route through it.
- Allocation contract: AST objects are bump-allocated and normally never individually freed; explicit deallocation hooks exist for non-trivial side allocations via `AddDeallocation` / `addDestruction`.
- Visible risks:
  - the header exposes a very large mutable surface with many side tables; cache invalidation and lifecycle sequencing are critical.
  - `cleanup()` intentionally renders much of the context unusable afterward.
  - many APIs assume complete/non-dependent types or specific language modes; misuse often yields asserts or null/empty `QualType`.
- Study notes:
  - Read this as a set of domains: allocation, type construction, type queries/layout, comments/docs, template instantiation metadata, ObjC support, module/import tracking, codegen-facing helpers.
  - The placement `operator new` / `new[]` definitions at the bottom are ABI-relevant for all AST node allocation patterns.
  - `DenseMapInfo<FoldingSetNodeID>` specialization is defined here to enable `FoldingSetNodeID` as a dense key.
