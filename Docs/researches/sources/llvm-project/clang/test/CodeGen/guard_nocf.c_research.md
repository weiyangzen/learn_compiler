# Research: sources/llvm-project/clang/test/CodeGen/guard_nocf.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/guard_nocf.c`
Purpose: verifies lowering of `__declspec(guard(nocf))` / `__attribute__((guard(nocf)))` to `"guard_nocf"` call attributes on indirect calls, including inlining behavior. Important symbols are `target_func`, `func_ptr`, `nocf0`, `nocf0_gnu_style`, `cf0`, `nocf1`, `nocf2`, `nocf3`, and `cf1`. Dependencies are Windows control-flow-guard attribute handling for MSVC and MinGW targets. Integration role is security-sensitive backend metadata correctness; risks are missing the attribute where required or incorrectly propagating it through inlining.
