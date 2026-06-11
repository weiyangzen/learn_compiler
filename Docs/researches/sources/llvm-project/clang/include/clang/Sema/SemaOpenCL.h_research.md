# Research: sources/llvm-project/clang/include/clang/Sema/SemaOpenCL.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaOpenCL.h`
- Purpose: OpenCL semantic checker for attributes and several builtin families, especially pipes, address-space conversions, enqueue-kernel calls, and NDRange/block interactions.
- Important symbols: `handleNoSVMAttr`, `handleAccessAttr`, `handleSubGroupSize`, `checkBuiltinRWPipe`, `checkBuiltinReserveRWPipe`, `checkBuiltinCommitRWPipe`, `checkBuiltinPipePackets`, `checkBuiltinToAddr`, `checkBuiltinEnqueueKernel`, `checkBuiltinKernelWorkGroupSize`, `checkBuiltinNDRangeAndBlock`.
- Dependencies: `CallExpr`, `Decl`, `ParsedAttr`, and `SemaBase`.
- Integration/risk/study notes: the API aligns closely with OpenCL spec sections cited in comments, so this layer is spec-driven; the main risk is complex overload/argument-shape validation for builtins like `enqueue_kernel` that have multiple legal signatures.
