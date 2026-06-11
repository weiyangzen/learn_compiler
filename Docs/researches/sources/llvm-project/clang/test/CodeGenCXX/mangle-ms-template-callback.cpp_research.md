# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-template-callback.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-template-callback.cpp`
Purpose: tests template partial specialization mangling when the template argument is a callback signature, function pointer, block pointer, or member-function pointer. `C<Ret(void)>`, `C<Ret(*)(void)>`, `C<Ret(^)(void)>`, `C<void (Z::*)(void)>`, plus `WrapFnPtr`/`WrapFnRef`, exercise several callable categories under MS ABI. Integration role: ensures callback forms remain distinguishable even when their type syntax is close. Risk: block pointers are Clang-only here, so compatibility is internal rather than MSVC-derived.
