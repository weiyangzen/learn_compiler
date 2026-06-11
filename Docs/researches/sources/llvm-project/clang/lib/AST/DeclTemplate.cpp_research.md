# Research: sources/llvm-project/clang/lib/AST/DeclTemplate.cpp

Source group: `group-004829-80c9a0577506`
Grouped report: `Docs/researches/groups/group-004829-80c9a0577506_research.md`

## `sources/llvm-project/clang/lib/AST/DeclTemplate.cpp`
- Purpose: main implementation for template declaration AST nodes, template parameter lists, redeclarable template common state, and class/var/function template specialization machinery.
- Important symbols: `TemplateParameterList` construction/profile/constraint helpers; `AdoptTemplateParameterList`; `RedeclarableTemplateDecl` common-pointer and lazy-specialization loading; `findSpecializationImpl` / `addSpecializationImpl`; factories and specialization registries for function/class/var templates and partial specializations; `ExplicitInstantiationDecl`; `adjustDeclToTemplate` and `getReplacedTemplateParameter`.
- Dependencies/configuration: uses `ASTContext` arena allocation/destruction hooks, `ASTMutationListener`, `ExternalASTSource` for lazy specialization loading, `FoldingSetVector` profiling for specialization lookup, `ODRHash` indirectly via other decls, and template/type/location utilities.
- Integration role: this is the AST storage and lookup backbone for template redeclaration chains, explicit instantiations, partial specializations, injected arguments, builtin templates, and concept-related template entities.
- Risks: heavy reliance on canonical-vs-most-recent decl discipline, trailing-object layouts, and profile correctness for specialization lookup; lazy external loading means behavior can depend on whether AST data has been materialized yet.
- Study notes: the most important flow is `TemplateParameterList` adoption plus `RedeclarableTemplateDecl` specialization management; partial-specialization profiling and explicit-instantiation source-range logic are good spots for subtle ABI/serialization issues.
