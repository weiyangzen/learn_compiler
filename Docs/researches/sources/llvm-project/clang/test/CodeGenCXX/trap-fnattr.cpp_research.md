# Research: sources/llvm-project/clang/test/CodeGenCXX/trap-fnattr.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/trap-fnattr.cpp`
Verifies `-ftrap-function=mytrap` adds the `"trap-func-name"` attribute to emitted `llvm.trap` and `llvm.ubsantrap` calls, but not when the option is absent. The file covers both explicit `__builtin_trap` and trapv overflow lowering. This is small but relevant to downstream trap lowering and tooling that inspects call attributes.
