# Research: sources/llvm-project/clang/lib/Headers/llvm_offload_wrappers/__llvm_offload_host.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/llvm_offload_wrappers/__llvm_offload_host.h`
Host-side companion to the shared offload helper. It includes `"__llvm_offload.h"` and adds `llvmLaunchKernel(const void *func, dim3 gridDim, dim3 blockDim, void **args, size_t sharedMem = 0, void *stream = 0);` in `extern "C"`. This is the host launch ABI counterpart to `__llvmPushCallConfiguration`, likely used by compiler-generated kernel launch lowering. Risk centers on ABI expectations for `dim3`, argument packing via `void **args`, and backend/runtime coordination.
