# Research: sources/llvm-project/clang/test/CodeGenCXX/thunks-ehspec.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunks-ehspec.cpp`
Ensures thunks for `noexcept` secondary overrides do not wrap calls in EH terminate scopes, even for varargs. The checks require plain `tail call` / `musttail call` instead of `invoke`. This is important for keeping thunk IR minimal and exception-spec-correct.
