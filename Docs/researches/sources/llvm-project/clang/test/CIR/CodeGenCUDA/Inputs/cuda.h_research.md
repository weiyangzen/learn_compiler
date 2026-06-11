# Research: sources/llvm-project/clang/test/CIR/CodeGenCUDA/Inputs/cuda.h

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCUDA/Inputs/cuda.h`
Purpose: minimal test-only CUDA/HIP header used to make host/device/kernel parsing and launch lowering possible without real SDK headers. Important symbols are attribute macros (`__device__`, `__global__`, `__host__`, etc.), `dim3`, and the alternative HIP / LLVM offload / CUDA launch APIs such as `__hipPushCallConfiguration`, `hipLaunchKernel[_spt]`, `__cudaPushCallConfiguration`, and `cudaLaunchKernel`; dependencies are feature macros `__HIP__`, `__CUDA__`, `__OFFLOAD_VIA_LLVM__`, and `HIP_API_PER_THREAD_DEFAULT_STREAM`. Integration role: this file defines the ABI surface expected by CIR HIP/CUDA tests; risk/study note: it intentionally models only the declarations needed by tests, so it is a compatibility shim, not a faithful SDK substitute.
