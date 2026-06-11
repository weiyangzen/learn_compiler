# Research: sources/llvm-project/clang/include/clang/AST/RecursiveASTVisitor.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/RecursiveASTVisitor.h`
Major CRTP traversal framework for Clang ASTs. It defines traversal, walk-up, and visit layers across decls, stmts, types, typelocs, attrs, template constructs, concepts, OpenMP/OpenACC, coroutines, HLSL, SYCL, and Objective-C, with configurable policies such as postorder, implicit-code visitation, template instantiation traversal, and lambda-body handling. Important implementation techniques are `TRY_TO`, generated `Traverse*`/`Visit*`/`WalkUpFrom*` methods from node lists, statement data-recursion queueing, and careful handling of syntactic vs semantic forms. Main risks are extension hazards and semantic traps: overriding traversal methods changes callback behavior, some nodes intentionally skip implicit or duplicated structure, and numerous comments warn about double-visits, hidden children, and manual sync requirements.
