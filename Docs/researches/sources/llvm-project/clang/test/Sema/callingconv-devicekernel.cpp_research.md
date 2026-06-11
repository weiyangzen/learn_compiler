# Research: sources/llvm-project/clang/test/Sema/callingconv-devicekernel.cpp

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/callingconv-devicekernel.cpp`
Purpose: validate `[[clang::device_kernel]]` visibility requirements on GPU/SPIR targets. Externally visible `kernel1`/`kernel3` are fine, while an anonymous-namespace function and a `static` function are rejected as not externally visible. Dependencies/config: AMDGCN, NVPTX, SPIR, SPIR-V triples. Study note: this is attribute semantic checking tied to linkage/visibility, not calling convention lowering.
