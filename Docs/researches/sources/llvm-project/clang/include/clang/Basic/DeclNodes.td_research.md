# Research: sources/llvm-project/clang/include/clang/Basic/DeclNodes.td

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DeclNodes.td`
TableGen declaration of the C/ObjC/C++/OpenMP/OpenACC/HLSL declaration hierarchy. `DeclNode` adds parentage, abstractness, and diagnostic spelling strings, with `DeclContext` tagging context-carrying nodes; the tree covers namespaces, tags, functions, variables, templates, Objective-C containers/methods, blocks, captured decls, OpenMP decls, and more. It depends on `ASTNode.td` and `AttrSubject`, and is used to generate AST node kind metadata and probably visitor/support code. Study note: the `DiagSpelling` field is important because it standardizes human-facing wording for diagnostic messages tied to declaration categories.
