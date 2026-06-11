# Research: sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-call-addrspace-cast.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-call-addrspace-cast.cpp`
- Purpose: checks pointer argument lowering when passing AMDGPU global/private pointers to functions expecting flat pointers.
- Key symbols: `globalVar`, `takes_ptr`, `call_with_global_ptr()`, `call_with_local_ptr()`.
- Configuration: `amdgcn-amd-amdhsa` target, with checks for globals in AS1 and stack allocas in AS5.
- Integration role: validates explicit `cir.cast address_space` insertion for both globals and local `alloca` results before calls.
- Risks/study notes: stack allocation AS matters on AMDGPU; if CIR modeled local allocas as flat pointers, the test would miss backend-specific correctness issues.
