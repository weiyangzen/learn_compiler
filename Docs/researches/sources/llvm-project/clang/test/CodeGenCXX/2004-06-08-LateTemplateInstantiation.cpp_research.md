# Research: sources/llvm-project/clang/test/CodeGenCXX/2004-06-08-LateTemplateInstantiation.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2004-06-08-LateTemplateInstantiation.cpp`
Regression for late template instantiation affecting parameter passing and address-of-function formation (`foo(baz())`, `return (void*)foo`). It exercises template instantiation timing without explicit FileCheck.
