# Research: sources/llvm-project/clang/test/SemaOpenACC/declare-construct-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/declare-construct-ast.cpp`
- Purpose: AST regression for `#pragma acc declare` at global, namespace, class, function, and template scopes.
- Key symbols/config: Covers clauses `deviceptr`, `copyin`, `create`, `link`, `device_resident`, `present`, `copy`, and `copyout`; uses static data members, locals, namespace vars, function templates, member templates, and NTTP-sized arrays. FileCheck validates `OpenACCDeclareDecl`, clause modifier capture, `ArraySectionExpr` for `link(GlobalArray4[1:1])`, and correct instantiated AST for dependent classes/functions.
- Integration/risk/study notes: This is the most comprehensive AST file in the set and effectively documents how `declare` attaches to declarations across scopes. Key study areas are scope-sensitive capture, dependent member instantiation, and clause modifier ordering on `declare`.
