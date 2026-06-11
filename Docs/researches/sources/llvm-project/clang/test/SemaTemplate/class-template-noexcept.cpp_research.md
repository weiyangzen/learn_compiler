# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-noexcept.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-noexcept.cpp`
Checks template matching when a function type contains a dependent `noexcept` specification. `func<U>() noexcept(U::X)` is passed to `foo(void(B...) noexcept(x))`, and `foo(func<A>)` is expected not to match. Integration role is function-type formation and template deduction with dependent exception specifications.
