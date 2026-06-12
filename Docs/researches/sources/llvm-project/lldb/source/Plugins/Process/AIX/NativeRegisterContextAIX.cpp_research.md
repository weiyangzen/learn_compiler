# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeRegisterContextAIX.cpp

## Purpose
Provides shared AIX native-register-context behavior, especially byte order selection and generic ptrace register-set transfer helpers.

## Important APIs/data structures
`NativeRegisterContextAIX::GetByteOrder`, `ReadRegisterRaw`, `WriteRegisterRaw`, `ReadGPR`, `WriteGPR`, `ReadFPR`, `WriteFPR`, `ReadVMX`, `WriteVMX`, `ReadVSX`, `WriteVSX`, `ReadRegisterSet`, and `WriteRegisterSet`.

## Control flow
Byte order is taken from the process architecture. GPR reads/writes call `ReadRegisterSet` and `WriteRegisterSet`; floating/vector register-set functions currently return unimplemented. Register-set transfer resolves the thread ID and calls `NativeProcessAIX::PtraceWrapper` with the requested buffer.

## Dependencies
Depends on `NativeThreadAIX`, `NativeProcessAIX`, LLDB register info interfaces, `Status`, `RegisterValue`, and AIX ptrace register-set requests.

## Integration points
Acts as the common base for architecture-specific AIX register contexts, currently ppc64, which supply concrete register buffers and register layout.

## Risks
Raw single-register helpers are unimplemented, so subclasses must handle per-register reads/writes. FPR/VMX/VSX report unimplemented even though the ppc64 register sets are declared.

## Test/build signals
AIX register tests should show GPR availability and clear unimplemented errors for unsupported register banks.
