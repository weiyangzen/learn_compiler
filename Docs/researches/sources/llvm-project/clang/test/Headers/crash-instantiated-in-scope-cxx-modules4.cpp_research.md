# Research: sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules4.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules4.cpp`
- Purpose: Module-map regression involving shared textual headers, lambdas inside virtual override bodies, and cross-module reuse.
- Notes: `CallbackUnaryHandler::RunHandler` contains a lambda over `call`, while `foo1` and `foo2` both use `foo.h`; risk area is duplicate/local declaration identity across multiple PCM consumers.
