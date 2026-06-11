# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-variadic-call.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-variadic-call.c`
Purpose: exhaustive ABI test for variadic calls on AMDGPU in C23, including scalar promotions, `_Float16`/`__fp16`/`__bf16`, vectors, structs, unions, and mixed packs. Important symbols/config: sinks `sink_0/1/2`, test functions `zero_varargs` through `multiple_two`, and explicit checks of promotion rules and aggregate coercions; integration is frontend call lowering for variadics on AMDGPU. Risks/study notes: half-type behavior is intentionally split (`_Float16` stays half, `__fp16` promotes to double), which is subtle and easy to regress.
