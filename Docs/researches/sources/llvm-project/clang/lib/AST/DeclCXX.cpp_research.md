# Research: sources/llvm-project/clang/lib/AST/DeclCXX.cpp

Source group: `group-004828-37290fe3e2f9`
Grouped report: `Docs/researches/groups/group-004828-37290fe3e2f9_research.md`

## `sources/llvm-project/clang/lib/AST/DeclCXX.cpp`
- Purpose: implementation of C++-specific declaration AST nodes and semantic property caching, especially `CXXRecordDecl`, methods/ctors/dtors/conversions, namespaces/using declarations, lambdas, structured bindings, and MS extensions.
- Important symbols:
  - `CXXRecordDecl::DefinitionData` is the central cached state for class properties: aggregate-ness, POD-ness, standard-layout, trivial special members, constexpr/destructor traits, lambda metadata, conversions, and ODR hash.
  - `setBases` and `addedMember` are the two main mutators that derive class semantic flags from bases and members.
  - `addedClassSubobject`, `finishedDefaultedOrDeletedMember`, `addedEligibleSpecialMemberFunction` maintain special-member triviality/deletion/overload-resolution state.
  - Lambda support flows through `CreateLambda`, `getLambdaCallOperator`, `getLambdaStaticInvoker`, captures APIs, numbering, and template-parameter accessors.
  - Method/class queries such as `getDevirtualizedMethod`, `isUsualDeallocationFunction`, `isCopyAssignmentOperator`, `isLiteral`, `isInterfaceLike`, `completeDefinition` encode a large amount of C++ rule logic.
- Dependencies/configuration:
  - Depends on `ASTContext`, `LangOptions`, `TargetInfo`, `ODRHash`, `ASTUnresolvedSet`, `ExternalASTSource`, type system classes, and diagnostics (`DiagnosticAST`).
  - Many branches are language-version gated: C++11/14/17/20/23, Apple kext mode, HLSL mode, ARC, aligned allocation, pointer-field-protection ABI.
- Integration role:
  - This file is where AST nodes become semantically rich enough for Sema, diagnostics, codegen decisions, ABI queries, and module merging.
  - Cached class flags directly influence overload resolution, trivial ABI decisions, constexpr eligibility, copyability, aggregate initialization, virtual dispatch devirtualization, and serialization consistency (`getODRHash`).
  - Namespace / using / linkage / unresolved-using decl implementations also plug into generic `Decl` / `DeclContext` infrastructure from `DeclBase.cpp`.
- Risks:
  - `DefinitionData` is high-coupling state: missing a flag update in `setBases`, `addedMember`, or completion paths can silently misclassify class traits.
  - Language-version conditionals are dense; compatibility behavior can shift for aggregates, literal types, explicit init attributes, and lambda construction/assignment.
  - Visible conversion collection across virtual bases is nontrivial and easy to regress.
  - Devirtualization logic is conservative but still depends on AST shape (`DeclRefExpr`, `MemberExpr`, ptr-to-member ops) and “effective final” reasoning.
- Study notes:
  - Read `DefinitionData` initialization first, then `setBases`, then `addedMember`; that is the core class-property pipeline.
  - Treat lambda handling as a separate subsystem layered on `CXXRecordDecl`.
  - Constructors/destructors/method helpers mostly answer standard-rule questions from cached AST state rather than recomputing from scratch.
