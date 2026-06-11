# Research: sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-target-lowering-as.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-target-lowering-as.cpp`
- Purpose: targeted test for `LangAddressSpaceAttr -> TargetAddressSpaceAttr` conversion in `cir-target-lowering`.
- Key symbols: globals `g_global`, `g_constant`; `func_ptr_args(...)`; `get_globals()`.
- Configuration: uses pre/post lowering IR dumps and explicitly documents AMDGPU mappings: global `1`, local `3`, constant `4`, private `5`.
- Integration role: covers three lowering surfaces called out in comments: `GlobalOp`, `FuncOp` pointer argument types, and `get_global` result pointer types.
- Risks/study notes: this file is about attribute conversion, not runtime semantics; it intentionally avoids unsupported `opencl_local/private` globals and instead exercises those spaces through parameter types.
