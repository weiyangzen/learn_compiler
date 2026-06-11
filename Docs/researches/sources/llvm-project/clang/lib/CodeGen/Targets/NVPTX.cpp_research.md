# Research: sources/llvm-project/clang/lib/CodeGen/Targets/NVPTX.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/NVPTX.cpp`
- Purpose: NVPTX device ABI lowering, CUDA/OpenCL kernel attribute emission, NVVM metadata generation, sync-scope mapping, and CUDA builtin texture/surface handling.
- Important symbols: `NVPTXABIInfo::isUnsupportedType`, `coerceToIntArrayWithLimit`, `classifyArgumentType`, `classifyReturnType`, `computeInfo`; `NVPTXTargetCodeGenInfo::setTargetAttributes`, `addNVVMMetadata`, `getNullPointer`, `getDeviceKernelCallingConv`, `handleCUDALaunchBoundsAttr`.
- Dependencies/integration: depends on CUDA/OpenMP/OpenCL language modes, NVVM intrinsics/attrs, `DeviceKernelAttr`/`CUDAGlobalAttr`, `CUDAGridConstantAttr`, surface/texture builtin rewriting to `i64`, and OpenCL local/generic address spaces for null-pointer materialization.
- Risks/study notes: variadic args are forced to plain `getDirect()` regardless of required-arg classification. OpenMP target-device mode coerces unsupported return types into integer arrays instead of indirect passing. Local-AS null is emitted via generic-AS cast, which is ABI-sensitive and target-lowering dependent.
