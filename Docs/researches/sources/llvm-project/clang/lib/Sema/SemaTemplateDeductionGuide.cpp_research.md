# Research: sources/llvm-project/clang/lib/Sema/SemaTemplateDeductionGuide.cpp

Source group: `group-004981-2bf011da38fc`
Grouped report: `Docs/researches/groups/group-004981-2bf011da38fc_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateDeductionGuide.cpp`

Implements Clang Sema support for C++ class template argument deduction (CTAD), covering both implicit guides synthesized from constructors and synthesized guides for type alias templates. The file’s main job is to convert constructor/type-alias information into `CXXDeductionGuideDecl` / `FunctionTemplateDecl` AST nodes while preserving template parameter structure, constraints, default arguments, variadicness, and nested-template instantiation behavior.

Important symbols and flow:
- `HaveSameAssociatedConstraints` deduplicates CUDA/HIP implicit guides by comparing constructor signatures plus semantic equality of associated constraints.
- `ExtractTypeForDeductionGuide` is a `TreeTransform` used to rewrite constructor parameter types into deduction-guide-safe forms. It materializes typedefs/type aliases into the guide context and handles nested/member-template cases via `OuterInstantiationArgs` to avoid dangling references to outer template parameters.
- `buildDeductionGuide` is the central AST builder. It creates either a plain `CXXDeductionGuideDecl` or a templated guide, wires parameters/typedef decl contexts, sets access/implicitness, and performs CUDA duplicate suppression.
- `transformTemplateParam`, `transformTemplateParameter`, and `transformTemplateParameters` rebuild template parameter lists with adjusted depth/index, substitute defaults and constraints, and register mappings in `CurrentInstantiationScope`. This is core to turning constructor or alias template parameter spaces into guide parameter spaces.
- `ConvertConstructorToDeductionGuideTransform` drives constructor-to-guide lowering. `transformConstructor` merges class-template and constructor-template parameters, rewrites requires-clauses, transforms function parameter types, combines class and constructor associated constraints, and emits the implicit guide. `buildSimpleDeductionGuide` synthesizes zero-arg, copy, and aggregate-style guides.
- Alias-template CTAD is handled by `BuildDeductionGuideForTypeAlias`, `buildAssociatedConstraints`, `buildIsDeducibleConstraint`, `getRHSTemplateDeclAndArgs`, `DeclareImplicitDeductionGuidesForTypeAlias`, and `DeclareAggregateDeductionGuideForTypeAlias`. This path deduces source-guide return template arguments against the alias RHS, rebuilds the surviving template parameter list for the alias guide, instantiates a transformed guide, and attaches the extra `is_deducible` constraint mandated by the standard model used here.
- Public integration points are `Sema::DeclareAggregateDeductionGuideFromInitList` and `Sema::DeclareImplicitDeductionGuides`, which dispatch between class templates and alias templates, guard against dependent/incomplete contexts, manage instantiation state, and cache aggregate deduction candidates with `AggregateDeductionCandidates`.

Dependencies and integration role:
- Depends heavily on Clang Sema/AST internals: `TreeTransform`, `TemplateDeclInstantiator`, `MultiLevelTemplateArgumentList`, `LocalInstantiationScope`, `InstantiatingTemplate`, `TypeTraitExpr`, `BuildFunctionType`, `SubstType`, `SubstExpr`, `DeduceTemplateArguments`, and AST decl/type node factories.
- Integrates directly into semantic analysis for CTAD declaration synthesis. This code constructs AST declarations that later participate in overload resolution and deduction, so correctness here affects both language conformance and downstream overload behavior.

Risks and tricky areas visible here:
- Nested/member-template depth rewriting is subtle throughout; many helpers manually adjust depth/index and constraint-instantiation depth. Off-by-one or missing retained levels would mis-bind template parameters or constraints.
- Alias-template guide synthesis relies on partial deduction behavior and explicitly notes a limitation: `DeduceTemplateArguments` stops at the first non-deducible argument, which is marked as a FIXME and could diverge from standard intent in edge cases.
- `buildAssociatedConstraints` and `buildIsDeducibleConstraint` operate on deliberately uninstantiated constraint ASTs; this is easy to break if surrounding instantiation conventions change.
- Non-template alias-guide cloning attaches a trailing requires-clause despite the inline comment noting a standards tension.
- Aggregate guide caching hashes only template pointer plus canonical param types; correctness depends on that being sufficient to uniquely identify aggregate candidates across contexts.
- Several paths use placeholder/defaulted expressions (`OpaqueValueExpr`) and synthesized typedef decls purely to preserve deduction semantics; later code must tolerate these synthetic nodes.

Study notes:
- Read this file as three pipelines: constructor CTAD, alias-template CTAD, and aggregate-guide CTAD.
- The key invariant is that synthesized guides must refer only to valid template parameters in their new depth/index space; most of the file exists to maintain that invariant across nested templates, requires-clauses, alias substitution, and typedef materialization.
- The copy candidate and “no constructors” empty candidate are synthesized explicitly in `DeclareImplicitDeductionGuides`, matching CTAD special cases rather than falling out of ordinary constructor iteration.
- The comments are unusually important here; several behaviors are driven by standard wording defects, CUDA duplicate suppression, and AST constraint-instantiation conventions rather than obvious type transformation rules.
