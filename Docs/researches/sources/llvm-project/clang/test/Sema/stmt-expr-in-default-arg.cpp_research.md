# Research: sources/llvm-project/clang/test/Sema/stmt-expr-in-default-arg.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/stmt-expr-in-default-arg.cpp`
C++20 test that GNU statement expressions cannot appear in default function arguments or default non-type template arguments. It exercises ordinary functions, lambdas, template lambdas, templates, and some intentionally malformed nested statement-expression syntax. Integration role is C++ language-rule rejection of GNU extensions in default arguments.
