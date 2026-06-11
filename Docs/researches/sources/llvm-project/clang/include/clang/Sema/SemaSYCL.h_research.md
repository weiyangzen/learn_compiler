# Research: sources/llvm-project/clang/include/clang/Sema/SemaSYCL.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaSYCL.h`
Declares SYCL-specific semantic support for device diagnostics, kernel attributes, deep device-type checking, unique stable name expressions, and kernel-call AST wrapping. Important APIs are `DiagIfDeviceCode`, `deepTypeCheckForDevice`, `BuildUniqueStableNameExpr` / `ActOnUniqueStableNameExpr`, `handleKernelAttr`, `handleKernelEntryPointAttr`, `CheckDeviceUseOfDecl`, `CheckSYCLExternalFunctionDecl`, `CheckSYCLEntryPointFunctionDecl`, and the `BuildSYCLKernelLaunchIdExpr` / `BuildSYCLKernelCallStmt` / `BuildUnresolvedSYCLKernelCallStmt` trio. It depends on `DenseSet<QualType>`, `ParsedAttr`, `Ownership.h`, and core AST nodes; integration-wise it bridges parsed SYCL attributes/functions into specialized AST statements (`SYCLKernelCallStmt` appears elsewhere in serialization enums). Risks are deferred device diagnostics and dependent-context kernel wrapping, where host/device legality and lookup timing must stay aligned.
