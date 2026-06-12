# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_arm64.h

## Purpose
Declares the AArch64 register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_arm64`, `ReadRegister`, `WriteRegister`, GPR/FPR hooks, `m_pcb_addr`, and `GetOsreldate`.

## Control flow
The thread supplies a PCB address; the implementation uses it plus optional OS release detection to read saved registers.

## Dependencies
Depends on POSIX arm64 register context, elf-core utilities, and `<optional>`.

## Integration points
Selected by `ThreadFreeBSDKernelCore` for `llvm::Triple::aarch64` targets.

## Risks
Header consumers see a read/write register context, but writes are intentionally unsupported for postmortem dumps.

## Test/build signals
Compilation and creation for AArch64 target architecture are the main signals.
