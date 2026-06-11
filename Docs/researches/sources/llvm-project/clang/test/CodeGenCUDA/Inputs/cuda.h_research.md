# Research: sources/llvm-project/clang/test/CodeGenCUDA/Inputs/cuda.h

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCUDA/Inputs/cuda.h`
Minimal CUDA/HIP support shim used by tests, defining host/device/global/shared attributes, `dim3`, kernel launch APIs for HIP/CUDA/LLVM offload, builtin vector structs (`char1`, `float4`, etc.), texture/surface marker types, and device `printf`. Integration role is test scaffolding for parsing and codegen of CUDA constructs; the risk is API drift because this is intentionally a simplified shadow header.
