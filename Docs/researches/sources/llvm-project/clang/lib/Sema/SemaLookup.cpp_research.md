# Research: sources/llvm-project/clang/lib/Sema/SemaLookup.cpp

Source group: `group-004974-770a31ab5e86`
Grouped report: `Docs/researches/groups/group-004974-770a31ab5e86_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaLookup.cpp`

- **Purpose:** central semantic name-lookup implementation for C, C++, Objective-C, OpenCL, HLSL, and module-aware lookup paths. This file owns unqualified/qualified lookup, overload-set shaping, ADL, builtin synthesis, visibility/reachability filtering, typo correction, visible-decl enumeration, and special-member lookup.
- **Important symbols / configuration:**
  - `UnqualUsingEntry` / `UnqualUsingDirectiveSet`: models transitive C++ `using namespace` effects for unqualified lookup.
  - `getIDNS`, `LookupResult::configure`, `LookupResult::resolveKind`: map lookup mode to identifier namespaces and collapse raw matches into `Found`, `FoundOverloaded`, `Ambiguous`, etc.
  - `LookupDirect`, `CppLookupName`, `LookupQualifiedName`, `LookupParsedName`, `LookupName`: main lookup pipeline.
  - Builtin handling: `LookupBuiltin`, OpenCL helpers (`getOpenCLEnumType`, `GetQualTypesForOpenCLBuiltin`, `InsertOCLBuiltinDeclarationsFromTable`), RISCV intrinsic manager hookup.
  - Implicit member injection: `ForceDeclarationOfImplicitMembers`, `DeclareImplicitMemberFunctionsWithName`, `LookupSpecialMember` and wrappers for ctor/assignment/dtor lookup.
  - Modules / visibility: `makeMergedDefinitionVisible`, `getDefiningModule`, `isUsableModule`, `isModuleVisible`, `isAcceptableSlow`, `isReachableSlow`, `findAcceptableDecl`.
  - ADL: `FindAssociatedClassesAndNamespaces`, `ArgumentDependentLookup`.
  - Typo correction: `TypoCorrectionConsumer`, `LookupPotentialTypoResult`, `CorrectTypo`, `diagnoseTypo`, `diagnoseMissingImport`.
  - Visible-decl traversal: `VisibleDeclsRecord`, `LookupVisibleHelper`, `LookupVisibleDecls`.
- **Dependencies:** heavily coupled to AST and Sema subsystems (`DeclContext`, `NamedDecl`, `CXXBasePaths`, templates, overload resolution, typo correction, module loader, preprocessor). Generated tables from `OpenCLBuiltins.inc` feed OpenCL builtin synthesis. Behavior is gated by many `LangOpts` flags: C++/C++11/C++23, OpenCL, HLSL, Objective-C, modules, MSVC compatibility, etc.
- **Integration role:** this is the semantic lookup hub between parsed names and actual declarations. Parser / semantic actions feed lookup requests here; the results drive overload resolution, access checking, module import diagnostics, special-member formation, builtin availability, and typo recovery.
- **Risks / sharp edges:**
  - Very high complexity and wide scope; small changes can affect unrelated languages or lookup modes.
  - Module visibility/reachability rules are subtle and partly implemented with caches / heuristics; several `FIXME` notes mark known fragility.
  - `LookupResult::resolveKind` contains delicate ambiguity pruning, tag-hiding, redeclaration preference, and internal-linkage equivalence logic.
  - Typo correction and visible-decl scans can be expensive; the file contains explicit performance guardrails and lazy-loading workarounds.
  - Some behavior is intentionally hacked around standard / implementation gaps, especially for placement allocation lookup, member specialization detection, and module-era ADL.
- **Study notes:** best entry path is `LookupParsedName` -> `LookupName` / `LookupQualifiedName` -> `LookupDirect` -> `LookupResult::resolveKind`. For modules, read `isAcceptableSlow` and `isModuleVisible`. For ADL, follow `FindAssociatedClassesAndNamespaces` then `ArgumentDependentLookup`. For typo recovery, start at `CorrectTypo`.
