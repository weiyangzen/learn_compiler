# Research: sources/llvm-project/clang/include/clang/AST/DeclVisitor.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclVisitor.h`
- Purpose: lightweight declaration visitor framework using static dispatch over `Decl::Kind`, for mutable and const declaration traversal.
- Important symbols:
  - `declvisitor::Base<Ptr, ImplClass, RetTy>`: core template implementing `Visit(Decl*)` dispatch and parent-fallback visit methods.
  - `DeclVisitor<ImplClass, RetTy>`: non-const wrapper using raw pointers.
  - `ConstDeclVisitor<ImplClass, RetTy>`: const-preserving wrapper using `llvm::make_const_ptr`.
- Dependencies/configuration:
  - Includes all major declaration families (`Decl`, `DeclCXX`, `DeclFriend`, `DeclObjC`, `DeclOpenACC`, `DeclOpenMP`, `DeclTemplate`) so generated visit methods cover the full decl hierarchy.
  - Relies on `clang/AST/DeclNodes.inc` macros to enumerate subclasses and inheritance.
- Integration role:
  - Provides a zero-runtime-overhead alternative to virtual visitor dispatch for clients walking declarations.
  - Default fallback methods mirror the declaration inheritance tree, so an implementation can override only broad categories if desired.
- Risks / sharp edges:
  - Coverage depends entirely on `DeclNodes.inc`; adding a new `Decl` kind without keeping the node list correct breaks dispatch.
  - `VisitDecl` default-constructs `RetTy`; callers relying on nontrivial return values must override appropriately.
  - No null check in `Visit`; callers are expected to pass a valid `Decl*`.
- Study notes:
  - This file is mostly macro-generated plumbing; the important part is the dispatch/fallback pattern.
  - Compare with `StmtVisitor` / `RecursiveASTVisitor` elsewhere to understand Clang’s visitor family split.
