# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure.cpp`
Purpose: broad MSVC ctor-closure export test for inline/out-of-line ctors, templates, nested classes, constexpr defaults, and defaults requiring cleanups. Important symbols are `CtorWithClosure*`, `ClassWithClosure`, `TemplateWithClosure`, `ExportedTemplateWithClosure`, `NestedOuter::NestedInner`, `CtorClosureInline/OutOfLine`, and `ConstexprDefaultArg`; checks assert exported `??_F...` thunks call the real constructors with baked-in default arguments. Risk: default-arg thunk generation is easy to miss for template/nested/exported cases.
