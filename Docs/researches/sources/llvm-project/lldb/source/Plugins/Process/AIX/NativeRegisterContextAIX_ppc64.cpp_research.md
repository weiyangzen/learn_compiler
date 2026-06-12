# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeRegisterContextAIX_ppc64.cpp

## Purpose
Implements the AIX ppc64 native register context, including register-set definitions and GPR read/write support for PowerPC 64-bit targets.

## Important APIs/data structures
`CreateHostNativeRegisterContextAIX`, `NativeRegisterContextAIX_ppc64`, `g_reg_sets_ppc64`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `IsGPR`, `IsFPR`, `IsVMX`, `IsVSX`, and offset calculators.

## Control flow
The factory accepts ppc64 architectures and constructs this context. Constructor selects 32-bit or 64-bit GPR storage based on target address size and installs PPC register info. Register-set enumeration exposes GPR, FPR, VMX, and VSX sets. Per-register reads/writes currently handle GPRs by refreshing the GPR buffer, extracting/inserting bytes at register offsets, and writing the GPR bank back.

## Dependencies
Depends on PPC register enums, generated `RegisterInfos_ppc64`, `RegisterContextPOSIX_ppc64`, AIX base register context, and native thread/process ptrace transport.

## Integration points
Used by AIX native threads to expose registers to lldb-server and by higher-level stepping/breakpoint code that needs PC/SP and GPR state.

## Risks
FPR, VMX, VSX, and all-register save/restore paths are declared but not fully implemented. Offset calculations must match AIX and LLDB PPC register layouts, especially for 32-bit targets using the ppc64 context.

## Test/build signals
Build on ppc64 AIX and register read/write tests for GPRs are the principal signals; unsupported-bank accesses should fail clearly.
