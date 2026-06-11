# Research: sources/llvm-project/clang/lib/CodeGen/CGGPUBuiltin.cpp

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGGPUBuiltin.cpp`
- Purpose: lowers device-side `printf` builtins for GPU targets that do not use ordinary host varargs lowering, with target-specific entry points for NVPTX and AMDGPU.
- Important symbols: `GetVprintfDeclaration` interns/validates `vprintf`; `packArgsIntoNVPTXFormatBuffer` packs promoted scalar varargs into an `alloca`d LLVM struct and returns `{i8* buffer, size}`; `containsNonScalarVarargs` rejects aggregates; `EmitDevicePrintfCallExpr` is the shared printf path with optional size argument.
- Dependencies/integration: depends on `CodeGenFunction`, `CallArgList`, `DataLayout`, and LLVM AMDGPU helper `emitAMDGPUPrintfCall`; exported through `CodeGenFunction::EmitNVPTXDevicePrintfCallExpr` and `EmitAMDGPUDevicePrintfCallExpr`.
- Risks: packing assumes printf varargs are scalar-only and relies on LLVM struct layout matching Clang expectations for these promoted scalars; size is truncated to `i32` for buffered modes; unsupported non-scalar varargs become frontend errors and constant fallback values.
- Study notes: NVPTX lowers to `vprintf(fmt, packed_args)`; AMDGPU builds a plain scalar argument vector and delegates formatting/packing policy to `llvm::emitAMDGPUPrintfCall`, with buffering controlled by `TargetOptions::AMDGPUPrintfKind`.
