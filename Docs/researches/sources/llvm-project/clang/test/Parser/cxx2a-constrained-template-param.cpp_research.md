# Research: sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param.cpp`
- Purpose: constrained template-parameter coverage for type concepts, bad non-type/template-template concept use, and an annotation-lifetime regression.
- Key items: namespaces `type`, `non_type`, `temp`, `PR67235`.
- Role / risks / notes: distinguishes “type concept” from other concepts in parser/sema integration; `PR67235` protects annotation lifetime through lambdas in defaults.
