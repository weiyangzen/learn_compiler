# Research: sources/llvm-project/clang/test/CodeGenCXX/predefined-expr.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/predefined-expr.cpp`
Exhaustive golden test for predefined function-name expressions across namespaces, templates, anonymous/local/unnamed classes, constructors/destructors, cv/ref qualifiers, lambdas, captured statements, and blocks. It is the main reference file for Clang’s pretty-function formatting behavior; any naming-format change will hit many checks here.
