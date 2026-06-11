# Research: sources/llvm-project/clang/lib/AST/Type.cpp

Source group: `group-004840-9bdd05b256a5`
Grouped report: `Docs/researches/groups/group-004840-9bdd05b256a5_research.md`

## `sources/llvm-project/clang/lib/AST/Type.cpp`
Purpose: core implementation of Clang’s semantic type system. This file defines qualifier logic, type classification/predicates, desugaring/canonicalization, uniquing profiles for arena-allocated type nodes, Objective-C/C++/target-specific type transformations, and cached linkage / visibility properties used across semantic analysis and ABI-sensitive codegen.

Important symbols/configuration:
- `Qualifiers` and `QualType` helpers: qualifier superset checks, constant-storage checks, postfix declarator detection, desugaring, Objective-C substitution, ARC/lifetime queries, POD/trivial/layout/literal predicates.
- Type-node constructors / `Profile(...)` methods for arrays, vectors, matrices, bit-int, typedef/using, attributed types, template specializations, pack indexing, function proto types, Objective-C object types, HLSL resource wrappers, overflow-behavior wrappers. These drive `ASTContext` uniquing via `llvm::FoldingSet`.
- `SimpleTransformVisitor`, `SubstObjCTypeArgsVisitor`, `StripObjCKindOfTypeVisitor`: recursive rebuild visitors that preserve qualifiers while rewriting nested types.
- `FunctionProtoType` stores ABI-relevant details: calling convention, qualifiers, exception spec, SME attributes, parameter attributes, trailing return, CFI salt/unchecked-callee, and `FunctionEffects`.
- Target / language switches appear throughout: `LangOpts`, `TargetInfo`, `TargetCXXABI`, OpenCL/SYCL/CUDA/HLSL/WebAssembly/SVE/RVV/HLSL builtin handling, MS ABI member-pointer incompleteness rule.

Dependencies:
- Heavy coupling to `ASTContext`, declaration nodes (`Decl*`, `CXXRecordDecl`, Objective-C decls, templates), expressions for dependent sizes/noexcept/effects, and Clang basic enums (`LangAS`, exception-spec kinds, calling convs, elaborated keywords).
- Uses generated macro tables from `TypeNodes.inc`, builtin-type defs, vector-type defs, and attribute enums to keep behavior synchronized with type-class inventories.

Integration role:
- This is the semantic backbone underneath parsing, Sema, template instantiation, diagnostic printing, ABI classification, and codegen queries. Many “is X type?” decisions here directly control language-rule enforcement and target lowering behavior.
- The linkage cache (`TypePropertyCache`, `computeCachedProperties`, `LinkageComputer`) feeds visibility / ODR-sensitive logic without recomputing full type graphs.

Risks:
- Very high regression surface: small changes alter canonicalization, dependence bits, or qualifier propagation and can silently break template behavior, overload resolution, mangling, ARC, or target address-space legality.
- Visitor-based transforms must preserve sugar vs canonical form carefully; returning rebuilt types unnecessarily can perturb pointer identity and uniquing assumptions.
- Function type packing is dense and ABI-sensitive; mismatched trailing-object layout or missing dependence propagation would be hard to diagnose.
- Target-specific branches are numerous; adding new address spaces / builtins / calling conventions requires updating many predicates to avoid inconsistent behavior.

Study notes:
- Read this as clusters: qualifier rules, type construction/profiling, sugar/desugaring, Objective-C substitution, scalar/type-trait predicates, linkage caching, then specialized extensions (`OverflowBehaviorType`, `FunctionEffect`, HLSL).
- The recurring pattern is: canonical type + dependence bits + trailing-object storage + `Profile` for uniquing.
- The `TypeNodes.inc` macro dispatches are the main extensibility point; adding a new `Type` subclass usually requires touching many switch/visitor sites in this file.
