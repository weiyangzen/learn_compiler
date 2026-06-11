# Research: sources/llvm-project/clang/examples/AnnotateFunctions/AnnotateFunctions.cpp

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/examples/AnnotateFunctions/AnnotateFunctions.cpp`
Example `PluginASTAction` plus pragma handler that annotates every top-level `FunctionDecl` with implicit `AnnotateAttr("example_annotation")` after `#pragma enable_annotate`. Important globals are `EnableAnnotate` and `HandledDecl`; `PragmaAnnotateHandler` enforces pragma placement before declarations and emits a custom diagnostic otherwise. Integration role is demonstrating frontend plugin + pragma registration; risk is process-global state that is not reset between translation units or plugin invocations.
