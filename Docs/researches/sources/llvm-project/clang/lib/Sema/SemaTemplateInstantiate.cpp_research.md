# Research: sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiate.cpp

Source group: `group-004982-0b08f0b8a503`
Grouped report: `Docs/researches/groups/group-004982-0b08f0b8a503_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiate.cpp`

Purpose: core semantic-engine support for C++ template instantiation in Clang Sema. This slice covers how Clang gathers template argument environments, tracks instantiation contexts for diagnostics/recursion control, substitutes types/expressions/declarations through `TreeTransform`, and instantiates class/enum bodies, member initializers, constraints, parameter packs, and explicit/implicit member instantiations.

Important symbols and configuration:
- `TemplateInstArgsHelpers::{Response, Handle*}`: state machine for `Sema::getTemplateInstantiationArgs`, walking enclosing decls/contexts and accumulating a `MultiLevelTemplateArgumentList`. Special cases include explicit specializations, member specializations, generic lambdas, type alias templates, implicit concept specializations, and default substitution into template-template parameters.
- `Sema::getTemplateInstantiationArgs(...)`: central environment builder. Flags materially change behavior: `RelativeToPrimary`, `ForConstraintInstantiation`, `SkipForSpecialization`, and `ForDefaultArgumentSubstitution`.
- `Sema::CodeSynthesisContext` and `Sema::InstantiatingTemplate`: RAII stack for active instantiations. `isInstantiationRecord()` decides whether a context counts toward recursion depth. `pushCodeSynthesisContext` enforces `LangOpts.InstantiationDepth` and propagates constraint/parameter-mapping substitution state.
- `Sema::PrintInstantiationStack(...)`: diagnostic formatter for instantiation backtraces, including default args, deduction, constraints, synthesized functions, type alias templates, SYCL kernel launch states, and more.
- `TemplateInstantiator : TreeTransform<TemplateInstantiator>`: main substitution engine. Key toggles are `EvaluateConstraints`, `BailOutOnIncomplete`, and cached template-argument hashing for concept/parameter-mapping substitutions.
- High-risk transform hooks: `TransformDecl`, `TransformTemplateName`, `TransformTemplateTypeParmType`, `TransformDeclRefExpr`, `TransformFunctionParmPackExpr`, `TransformLambdaExpr`, `TransformRequiresExpr`, `Transform*Requirement`, `TransformFunctionProtoType`, and pack-specific helpers like `TryExpandParameterPacks`.
- Top-level Sema entry points implemented here include `SubstType`, `SubstExpr`, `SubstStmt`, `SubstTemplateArguments`, `SubstDefaultArgument`, `SubstBaseSpecifiers`, `InstantiateClass`, `InstantiateEnum`, `InstantiateClassTemplateSpecialization`, and `InstantiateClassMembers`.

Dependencies:
- Heavy AST/Sema coupling: `Decl*`, `Type*`, `Expr*`, `TypeLoc`, `FunctionProtoType`, `TemplateArgument`, `TemplateName`, `ConstraintSatisfaction`, `TemplateDeductionInfo`, `LambdaExpr`, `RequiresExpr`, `LocalInstantiationScope`, `TemplateDeclInstantiator`, and diagnostics IDs.
- Inherits generic rewrite/substitution behavior from `TreeTransform.h`, but overrides many cases for template packs, default args, lambdas, and concepts.
- Uses LLVM utilities for containers, profiling, assertions, and time tracing (`SmallVector`, `PointerUnion`, `FoldingSetNodeID`, `TimeTraceScope`, `SaveAndRestore`).

Integration role:
- This file sits on the hot path between parsed dependent AST and concrete instantiated AST. Other Sema operations call into it whenever a declaration/type/expression/constraint must be specialized.
- It also acts as the bookkeeping layer that keeps diagnostics coherent: instantiation stack notes, recursion-depth errors, module lookup cleanup, and preservation of “instantiated from” links for lambda call operators, members, and partial specializations.
- Constraint handling is woven into normal substitution rather than isolated; instantiation state affects whether constraints are evaluated, merely substituted, cached, or delayed.

Risks and tricky behavior:
- Many correctness branches depend on exact instantiation mode. Wrong `RelativeToPrimary` / `ForConstraintInstantiation` / `ArgPackSubstIndex` state can produce subtly wrong bindings or premature evaluation.
- Generic lambdas and lambdas inside alias templates are special-cased repeatedly, indicating fragile AST ownership/context assumptions.
- `ForgetSubstitution` / `RememberSubstitution` and partially substituted pack handling mutate the effective template-argument environment temporarily; mistakes here would be hard to debug.
- Constraint code mixes substitution, satisfaction checking, and diagnostic capture; failures may be preserved as `SubstitutionDiagnostic` nodes instead of hard errors.
- `InstantiateClassMembers` has platform-specific Windows behavior for nested explicit-instantiation declarations, so linkage/ABI behavior differs by target.
- Several comments mark known hacks or temporary fixes (`TransformTagType` for deduction guides, lambda body constraint evaluation, pack rewrite heuristics), which are likely maintenance hotspots.

Study notes:
- Read in this order: `getTemplateInstantiationArgs` -> `CodeSynthesisContext`/`InstantiatingTemplate` -> `TemplateInstantiator` core transform hooks -> top-level `Subst*` APIs -> class/enum instantiation paths.
- The most important mental model is that instantiation is not a single pass: Clang repeatedly builds the current template-argument environment, enters an instantiation context, substitutes through `TreeTransform`, then records local decl mappings in `LocalInstantiationScope`.
- For concepts work, focus on `EvaluateConstraints`, `TransformRequiresExpr*`, `TransformConstraint`, `SubstConceptTemplateArguments`, and `CheckConstraintSatisfaction` call sites.
- For pack-expansion issues, trace `TryExpandParameterPacks`, `TransformTemplateTypeParmType`, `TransformTemplateParmRefExpr`, `TransformFunctionParmPackRefExpr`, `PreparePackForExpansion`, and `SubstBaseSpecifiers`.
- For class-template behavior, the key path is `getPatternForClassTemplateSpecialization` -> `InstantiateClassImpl` -> `InstantiateClassMembers`.
