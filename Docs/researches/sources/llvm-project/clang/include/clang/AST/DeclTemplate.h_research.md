# Research: sources/llvm-project/clang/include/clang/AST/DeclTemplate.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclTemplate.h`
- Purpose: central AST declaration model for C++ templates, template parameters, specializations, concepts, and explicit instantiation records. It defines both storage/layout and the public query/update APIs other AST/Sema code will use.
- Important symbols:
  - `TemplateParameterList`: trailing-object container for `NamedDecl*` parameters plus optional requires-clause `Expr*`; tracks unexpanded packs, constrained params, injected template args, and source locations.
  - `TemplateArgumentList`: compact copied argument storage used by specialization records.
  - `DefaultArgStorage<ParmDecl, ArgType>`: shared mechanism for direct, inherited, and module-merged default template arguments using `PointerUnion` and optional chain nodes.
  - `TemplateDecl` / `RedeclarableTemplateDecl`: common bases for template declarations, with redeclaration-chain support and “instantiated from member template” tracking.
  - Concrete template decls: `FunctionTemplateDecl`, `ClassTemplateDecl`, `VarTemplateDecl`, `TypeAliasTemplateDecl`, `BuiltinTemplateDecl`, `ConceptDecl`.
  - Parameter decls: `TemplateTypeParmDecl`, `NonTypeTemplateParmDecl`, `TemplateTemplateParmDecl`, plus `TemplateParmPosition`.
  - Specialization nodes: `FunctionTemplateSpecializationInfo`, `ClassTemplateSpecializationDecl`, `ClassTemplatePartialSpecializationDecl`, `VarTemplateSpecializationDecl`, `VarTemplatePartialSpecializationDecl`, `MemberSpecializationInfo`, `DependentFunctionTemplateSpecializationInfo`.
  - Misc helpers: `getAsNamedDecl`, `getExpandedPackSize`, `getReplacedTemplateParameter`, `adjustDeclToTemplate`, `ExplicitInstantiationDecl`, `TemplateParamObjectDecl`.
- Dependencies/configuration:
  - Depends heavily on core AST types from `Decl*`, `Type`, `TemplateBase`, `ASTConcept`, `Redeclarable`, `SourceLocation`, `TemplateKinds`.
  - Uses LLVM storage/identity utilities extensively: `TrailingObjects`, `FoldingSet(FoldingSetVector)`, `PointerUnion`, `PointerIntPair`, `ArrayRef`.
  - Many APIs expose `ASTContext` because allocation, uniquing, canonicalization, and default-argument equivalence checks are context-owned.
- Integration role:
  - This is the structural contract between parser/Sema/template instantiation/deserialization and later consumers such as diagnostics, AST visitors, and codegen-facing queries.
  - Folding-set `Profile` methods make specialization lookup canonical and efficient for class/function/variable templates.
  - Source-range and “as written” fields preserve spelling details needed for diagnostics, serialization, refactoring, and explicit-instantiation reconstruction.
  - Concept and requires-clause support is integrated directly into template parameter lists and concept decls rather than bolted on separately.
- Risks / sharp edges:
  - Many invariants are only guarded by `assert`, especially around template specialization kind encoding (`TSK - 1`), trailing-object sizes, and pack-expansion indexing.
  - `FunctionTemplateDecl::isAbbreviated()` assumes the last template parameter is implicit when abbreviated syntax invented parameters exist; that is compact but brittle if parameter-list construction changes.
  - `DefaultArgStorage` has subtle inherited / merged-module state transitions; incorrect equivalence or ownership handling would corrupt visibility/default-arg provenance.
  - Specialization state is split across multiple representations: primary template, partial specialization, member-specialization info, explicit-instantiation info, and “as written” args.
  - Several APIs expose mutable pointers into context-owned storage; misuse elsewhere could break redeclaration/shared-common assumptions.
- Study notes:
  - Read this file as layers: parameter lists and defaults first, then generic template bases, then concrete template kinds, then specialization records.
  - Watch the repeated pattern across class and variable templates; the APIs are deliberately parallel.
  - The file shows Clang’s design preference for compact AST nodes plus side tables / shared-common records rather than large per-node state.
