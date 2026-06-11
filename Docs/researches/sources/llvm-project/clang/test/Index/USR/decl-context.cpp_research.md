# Research: sources/llvm-project/clang/test/Index/USR/decl-context.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/USR/decl-context.cpp`
USR test for anonymous namespaces inside different named namespaces (`ns`, `ns2`), checking declaration context encoding in generated USRs. Risk area is collision between same-named local entities in distinct anonymous contexts.
