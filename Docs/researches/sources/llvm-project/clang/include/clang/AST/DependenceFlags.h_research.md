# Research: sources/llvm-project/clang/include/clang/AST/DependenceFlags.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DependenceFlags.h`
- Purpose: defines the bitflag taxonomy for template dependence across expressions, types, nested-name-specifiers, template names, and template arguments, plus conversion helpers between them.
- Important symbols:
  - `ExprDependence`, `TypeDependence`, `NestedNameSpecifierDependence`, `TemplateNameDependence`, `TemplateArgumentDependence`.
  - `Dependence`: combined cross-node bitspace with constructors from the narrower enums and projection methods back out.
  - Helper conversions such as `toExprDependence`, `toTypeDependence`, `toTemplateArgumentDependence`, `turnTypeToValueDependence`, `toSyntacticDependence`, `toSemanticDependence`.
- Dependencies/configuration:
  - Uses `BitmaskEnum` support from Clang/LLVM and `LLVM_ENABLE_BITMASK_ENUMS_IN_NAMESPACE()`.
  - Common dependence enums for NNS/template names/arguments are macro-generated via `LLVM_COMMON_DEPENDENCE`.
- Integration role:
  - Standardizes how AST nodes record “dependent”, “instantiation-dependent”, “contains unexpanded pack”, “error-dependent”, and “variably modified” state.
  - The conversion helpers let callers aggregate dependence across heterogeneous AST node kinds without manually remapping bits.
  - Distinguishes syntactic vs semantic dependence propagation, which matters for template instantiation behavior.
- Risks / sharp edges:
  - Semantics are subtle: expression dependence separates `Type` and `Value`, while other node kinds only have a combined `Dependent` bit.
  - `Dependence::Dependent` is defined as `Type | Value`; code assuming it is an independent bit would be wrong.
  - Comments explicitly note qualifier cases where `Dependent` may need stripping; naïve propagation can over-mark nodes.
  - `toTypeDependence(ExprDependence)` intentionally cannot preserve `VariablyModified`, so conversions are lossy in some directions.
- Study notes:
  - This header is mainly semantic infrastructure. The comments are the important part, especially around instantiation/error dependence and syntactic vs semantic propagation.
  - The helper APIs show intended usage patterns better than the raw enums alone.
