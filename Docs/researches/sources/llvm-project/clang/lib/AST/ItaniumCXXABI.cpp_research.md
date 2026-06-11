# Research: sources/llvm-project/clang/lib/AST/ItaniumCXXABI.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/ItaniumCXXABI.cpp`
- Purpose: provides AST-side support for the Itanium C++ ABI, including mangling numbering context behavior and basic ABI queries.
- Important symbols: `findAnonymousUnionVarDeclName`, `DecompositionDeclName`, `DenseMapInfo<DecompositionDeclName>`, `ItaniumNumberingContext`, `ItaniumSYCLNumberingContext`, `ItaniumCXXABI`, `CreateItaniumCXXABI`, and `createItaniumNumberingContext`.
- ABI/configuration details: `ItaniumCXXABI` computes member-pointer width/alignment from `ptrdiff_t`, doubles width for member-function pointers, uses `thiscall` only for non-variadic x86 Windows GNU methods, treats “nearly empty” as dynamic class with non-virtual size equal to one pointer, and leaves unnamed-tag bookkeeping / exception-copy constructor hooks as no-ops.
- Dependencies: relies on `CXXABI` base class, `MangleContext`, `ItaniumMangleContext`, `MangleNumberingContext`, `TargetInfo`, `ASTRecordLayout`, `BindingDecl`, `DecompositionDecl`, and LLVM dense map support.
- Integration role: this is the AST abstraction layer that codegen and name mangling query for Itanium-family ABI rules; numbering contexts are especially important for lambdas, blocks, static locals, anonymous unions, and structured bindings.
- Risks: decomposition-declaration numbering depends only on binding identifier sequences, so semantic equivalence assumptions are name-based here; several ABI hooks intentionally return null/do nothing, so unsupported features must be handled elsewhere; SYCL device numbering assumes lambdas are host-mangled first.
- Study notes: the most distinctive logic is in mangling-number assignment, especially lambda signature-based numbering and the SYCL override that preserves device-side stable numbering.
