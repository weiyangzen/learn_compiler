# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_riscv64.h

## Purpose
Declares the riscv64 register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_riscv64`, per-register read/write, GPR/FPR hooks, and `m_pcb_addr`.

## Control flow
The class derives from POSIX riscv64 register context and uses a PCB address for read-only register data.

## Dependencies
Depends on `RegisterContextPOSIX_riscv64` and elf-core register utilities.

## Integration points
Selected by `ThreadFreeBSDKernelCore` for `llvm::Triple::riscv64` targets.

## Risks
Register writes are impossible for the postmortem process and should remain rejected.

## Test/build signals
Successful construction for riscv64 targets and register display from a core are the main signals.
