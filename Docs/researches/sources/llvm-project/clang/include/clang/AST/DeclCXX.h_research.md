# Research: sources/llvm-project/clang/include/clang/AST/DeclCXX.h

Source group: `group-004767-a5af9e5e6518`
Grouped report: `Docs/researches/groups/group-004767-a5af9e5e6518_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclCXX.h`
Primary C++ AST declaration header for Clang. It defines most non-template, non-friend C++ `Decl` subclasses plus supporting value types used to model class structure, special members, lambdas, using-declarations, linkage specs, decomposition bindings, MS extensions, and AST-only synthetic declarations.

Important symbols:
- `AccessSpecDecl`, `CXXBaseSpecifier`: syntax/semantic wrappers for member access sections and base-class entries. `CXXBaseSpecifier` stores normalized semantic access while preserving source-written access and pack-expansion state.
- `CXXRecordDecl`: central class-model node. Its `DefinitionData` bitfields cache semantic properties such as triviality, aggregate-ness, standard-layout, polymorphism, abstractness, inherited constructors, constexpr/trivial special members, visible conversions, bases / vbases, ODR hash, and friend list. `LambdaDefinitionData` extends this with capture/default-capture/template/mangling metadata.
- Special-member logic is heavily encoded in small predicates such as `needsImplicit*`, `needsOverloadResolutionFor*`, `defaulted*IsDeleted`, `hasSimple*`, `hasTrivial*`, `hasNonTrivial*`, and literal / structural / trivially-copyable queries. These are core semantic cache APIs for Sema, overload resolution, CodeGen, ABI, and diagnostics.
- Lambda support is deep: call operator lookup, static invoker, captures, mangling numbering, context declaration, dependency kind, generic-lambda template parameter access, capture-field mapping.
- Class hierarchy APIs: `setBases`, `lookupInBases`, `isDerivedFrom`, `isVirtuallyDerivedFrom`, `forallBases`, `getFinalOverriders`, `getIndirectPrimaryBases`, `MergeAccess`.
- Function/member declarations: `ExplicitSpecifier`, `CXXDeductionGuideDecl`, `RequiresExprBodyDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXConversionDecl`, `CXXCtorInitializer`.
- Name-import machinery: `UsingDirectiveDecl`, `NamespaceAliasDecl`, `UsingShadowDecl`, `BaseUsingDecl`, `UsingDecl`, `ConstructorUsingShadowDecl`, `UsingEnumDecl`, `UsingPackDecl`, `UnresolvedUsingValueDecl`, `UnresolvedUsingTypenameDecl`, `UnresolvedUsingIfExistsDecl`.
- Other notable AST-only declarations: `StaticAssertDecl`, `BindingDecl`, `DecompositionDecl`, `MSPropertyDecl`, `MSGuidDecl`, `UnnamedGlobalConstantDecl`, `LifetimeExtendedTemporaryDecl`.

Dependencies and integration:
- Builds on `Decl.h`, `DeclBase.h`, `Redeclarable.h`, `Expr.h`, `Stmt.h`, `TypeBase.h`, `TypeLoc.h`, `ExternalASTSource.h`, plus many LLVM ADTs (`PointerUnion`, `PointerIntPair`, `TinyPtrVector`, `TrailingObjects`).
- `CXXRecordDecl` friends `ASTDeclReader/Writer`, `ASTReader/Writer`, importer/merger classes: this header is tightly coupled to AST serialization and cross-AST merging.
- Several APIs assume Sema has populated invariants; asserts explicitly guard that computed flags are queried only after semantic completion.

Risks / sharp edges:
- `DefinitionData` and nested bitfields are ABI- and memory-layout-sensitive; many comments mention Microsoft ABI workarounds and serialization implications.
- Many predicates are cached-state views, not recomputation. Calling them before class completion or before Sema populates overload-resolution outcomes can trip assertions or yield incomplete answers.
- Friend lists are stored in reverse order; lookup structures and lazy pointers may deserialize on demand, so traversal order and mutation timing matter.
- Constructor trailing-object allocation (`InheritedConstructor`, `ExplicitSpecifier`) makes allocation-kind mismatches dangerous.
- Lambda numbering / context rules encode ABI-sensitive Itanium and MS behavior; modifications here can silently break mangling compatibility.

Study notes:
- Treat `CXXRecordDecl` as the semantic hub for “what Clang knows about a class”.
- Separate “as written” vs “semantic normalized” access/triviality/special-member concepts when reading code paths.
- For follow-up, pair this header with implementations of `completeDefinition`, base lookup, special-member synthesis, and AST serialization to see when cached flags become authoritative.
