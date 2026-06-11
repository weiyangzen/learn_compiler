# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/default-arguments.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/default-arguments.cpp`
- Lambda default-argument conformance and template-instantiation test. It covers valid defaults, missing trailing defaults, forbidden references to parameters or enclosing locals, and instantiation of default expressions only when used.
- Important symbols are `l1`, `l2`, `l3`, `NoDefaultCtor`, and template helpers `defargs_in_template_unused` / `defargs_in_template_used`. Integration is lambda call-operator synthesis plus default-argument instantiation timing.
