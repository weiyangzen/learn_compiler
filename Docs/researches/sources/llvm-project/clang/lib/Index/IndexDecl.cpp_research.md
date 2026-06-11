# Research: sources/llvm-project/clang/lib/Index/IndexDecl.cpp

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Index/IndexDecl.cpp`
- Purpose: indexes declarations, declaration contexts, template structures, and declaration-associated bodies/types using a `ConstDeclVisitor`.
- Important symbols/configuration: macros `TRY_DECL`/`TRY_TO` short-circuit on filtering or consumer failure; `IndexingDeclVisitor` centralizes handling for functions, vars, fields, ObjC entities, namespaces, using declarations, templates, concepts, friends, imports, and static asserts; `handleDeclarator()` indexes type source, qualifiers, params, default args, and trailing requires clauses; `gatherTemplatePseudoOverrides()` approximates specialization-to-pattern relations in class template specializations.
- Dependencies: `IndexingContext`, core AST decl/attr/template classes, `IndexDataConsumer`, `IndexSymbol`.
- Integration role: main declaration-side dispatcher for the indexing library, feeding `IndexingContext` with symbol declarations, references, relationships (`OverrideOf`, `SpecializationOf`, `AccessorOf`, `ExtendedBy`, `BaseOf`), and nested traversal into bodies/types/template args.
- Notable implementation details: Objective-C handling is extensive, including implicit accessors, synthesized ivars, category/interface/protocol relationships, and property-accessor relations; template parameter indexing honors defaults and concept constraints; free-standing tag definitions are handled differently from forward decls.
- Risks: behavior is highly policy-driven by `IndexingContext` flags (`shouldIndex`, parameter/template/local-symbol policies, implicit instantiations); pseudo-override matching for template specializations is approximate and name/arity based; some paths intentionally suppress duplicates by deferring to container-level handling.
- Study notes: this is the highest-value file for understanding index graph construction. Follow `VisitFunctionDecl`, `VisitObjCPropertyImplDecl`, `VisitTemplateDecl`, and `indexTopLevelDecl` to see how symbol identity, relationships, and recursive traversal are layered.
