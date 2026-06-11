# Research: sources/llvm-project/clang/include/clang/Sema/Template.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Template.h`
Major template-instantiation support header defining reusable sema-side data structures and the main declaration instantiator. Key types are `TemplateSubstitutionKind`, `MultiLevelTemplateArgumentList` (stacked template-argument environments with retained outer levels and mutable substitution), `DeducedTemplateArgument`, `LocalInstantiationScope` (maps template locals to instantiated decls, including packs and partial substitutions), and `TemplateDeclInstantiator` (a `DeclVisitor` that materializes instantiated declarations and tracks delayed partial specializations). Dependencies are broad: AST template declarations/types, `Sema`, LLVM containers, and `DeclNodes.inc`; integration role is central to C++ template specialization, rewriting, and declaration cloning. Risks include manual ownership (`new`/`delete` for cloned scopes and packs), mutable in-place argument replacement, and delicate scope semantics around packs/lambdas; study this file by following environment management first (`MultiLevelTemplateArgumentList`, `LocalInstantiationScope`) and only then the instantiator visitor.
