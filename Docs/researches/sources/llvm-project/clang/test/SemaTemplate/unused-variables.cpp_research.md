# Research: sources/llvm-project/clang/test/SemaTemplate/unused-variables.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/unused-variables.cpp`
Purpose: ensures `-Wunused` warnings in templates fire only for instantiated unused locals with destructor behavior respected. `f` and `g` create used/unused pairs, and only `g<X0, X1>` is explicitly instantiated. Study note: this is a template-instantiation gating check for warnings.
