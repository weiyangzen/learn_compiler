# Research: sources/llvm-project/clang/test/CIR/CodeGenHIP/simple.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenHIP/simple.cpp`
Purpose: minimal HIP/CUDA offload test covering host-only, device-only, and kernel entities plus host-side kernel launch lowering with the new HIP launch API and per-thread-stream variant. Important symbols are `__host__`/`__device__`/`__global__` functions, generated device stub `_Z24__device_stub__global_fni`, `dim3` construction, `__hipPushCallConfiguration` / `__hipPopCallConfiguration`, and `hipLaunchKernel` vs `hipLaunchKernel_spt`; dependencies are the local `cuda.h` shim, host/device target triples, `-x hip`, `-fcuda-is-device`, and `-fhip-new-launch-api`. Integration role: validates CIR’s split host/device compilation model and host-side launch plumbing; risk/study note: the host control-flow check is intentionally inverted-looking (`if configOK { } else { stub }` in CIR text), so the exact success/failure convention of the runtime call is worth double-checking when reading regressions.
