# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-error.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-error.c`
Negative test for MSVC-only `__emit`. It verifies the builtin requires a constant integer operand under `-fms-extensions`, so the integration role is Sema diagnostics rather than IR generation.
