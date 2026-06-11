# Research: sources/llvm-project/clang/test/AST/ast-dump-anonymous-class.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-anonymous-class.cpp`
Purpose: regression test for AST shape when accessing members of an anonymous subobject in regular functions, templates, and explicit instantiations. Key symbols are `S`, `accessInRegularFunction`, templated `accessInFunctionTemplate`, and its explicit instantiation; the critical invariant is placement of `MaterializeTemporaryExpr` so `MemberExpr` does not have a prvalue base. Risk is AST-node placement churn around temporaries and xvalue/lvalue modeling.
