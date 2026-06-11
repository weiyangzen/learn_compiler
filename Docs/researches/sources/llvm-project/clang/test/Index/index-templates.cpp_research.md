# Research: sources/llvm-project/clang/test/Index/index-templates.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-templates.cpp`
Large template AST/USR regression suite. It covers type, non-type, and template-template parameters; default template args; partial and explicit specializations of `vector`; explicit instantiation; dependent `using` declarations; dependent calls and overload sets; aggregate initialization with dependent typedefs; template-template defaults in `storage`; non-type enum/int template args; specialization of `foo<float, 9, ...>`; and alias templates. Integration is broad `-test-load-source` plus `-test-load-source-usrs` coverage, and the inline `FIXME`s indicate known gaps in emitted refs for some template parameters.
