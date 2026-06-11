# Research: sources/llvm-project/clang/test/AST/ast-dump-expr.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-expr.cpp`
- Purpose: C++ AST-dump regression suite for expression forms not covered by the C test, again checking both normal and serialized/PCH paths under `gnu++17` with exceptions enabled.
- Important symbols/configuration: local `std::type_info`/`bad_typeid`, placement `operator new`, and helper types `S`, `T`, `U` let the test exercise `throw`, pointer-to-member operators, all C++ casts, `new`/`delete`, member calls/destructors, `typeid`, lambdas, fold expressions, ADL-marked `CallExpr`, and a few issue regressions (`GH35300`, `GH143711`).
- Integration/risk/study notes: validates rich AST spellings such as `CXXMemberCallExpr`, `CXXTypeidExpr`, `CXXFoldExpr`, lambda record synthesis, and `adl` markers on calls. Risks are mostly output churn around template/disambiguator printing; multiple `FIXME`s document current AST omissions for `template` keyword usage and destructor spelling distinctions.
