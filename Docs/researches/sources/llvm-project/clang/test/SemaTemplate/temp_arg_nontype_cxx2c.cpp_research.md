# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx2c.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx2c.cpp`
C++2c-targeted tests for braced/init-list NTTP arguments with structural objects and defaulted class NTTP parameters. `A<Test t>`, `Auto<{0}>`, `Explicit<Constructor,{...}>`, default parameters `{}`, `{1,2}`, `{.b=5}`, brace warning on scalar `C<{42}>`, and constrained `Set<T>` cases are the key coverage. Integration role is forward-looking conformance for new braced NTTP forms; risk is evolving standard semantics and warning behavior.
