# Research: sources/llvm-project/clang/test/Driver/hip-spirv-backend-opt.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-opt.c`
Purpose: validates actual backend mode selection under `-use-spirv-backend` across `-S`, `--offload-device-only`, and `-fgpu-rdc`, and confirms the new driver does not invoke `llvm-spirv`. Important checks distinguish `-emit-obj`, `-emit-llvm-bc`, `-emit-llvm`, and `-S` on triple `spirv64-amd-amdhsa`, plus linker-wrapper extraction args. Integration role: option-to-action selection for the SPIR-V backend path. Risk/study note: this file documents a non-obvious design choice: RDC/device-only may intentionally stop at LLVM IR.
