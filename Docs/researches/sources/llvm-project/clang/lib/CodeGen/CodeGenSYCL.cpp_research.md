# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenSYCL.cpp

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenSYCL.cpp`
- Purpose: emits SYCL kernel caller offload entry-point functions and host-side handling for injected `SYCLKernelCallStmt`.
- Important symbols/configuration: `EmitSYCLKernelCallStmt` asserts such statements never reach device codegen; `SetSYCLKernelAttributes` marks kernels `DoesNotRecurse` and conditionally `MustProgress`; `CodeGenModule::EmitSYCLKernelCaller` requires `SYCLIsDevice`, extracts `SYCLKernelEntryPointAttr`, uses `OutlinedFunctionDecl` parameters/body, arranges a device kernel caller signature, creates an externally linked LLVM function with the computed kernel name, adds SYCL module ID metadata, and emits the body.
- Dependencies: depends on `CodeGenFunction`, `CodeGenModule`, AST SYCL nodes/attributes visible through included headers, and `CodeGenTypes::arrangeDeviceKernelCallerDeclaration`.
- Integration role: bridges front-end SYCL annotations/outlined bodies into backend-visible offload entry points with target-specific calling convention and attributes. It also enforces a host/device split through assertions.
- Risks: logic relies on AST invariants established earlier (`SYCLKernelCallStmt` body shape, valid `SYCLKernelEntryPointAttr`, available `OutlinedFunctionDecl`). Failures here are assertion-driven, so malformed earlier stages likely crash in debug builds rather than degrade gracefully.
- Study notes: this file is narrow but important for offload ABI. Trace `KernelInfo.GetKernelName()`, `arrangeDeviceKernelCallerDeclaration`, and `addSYCLModuleIdAttr()` to understand how device-side discovery and later SYCL linking identify these functions.
