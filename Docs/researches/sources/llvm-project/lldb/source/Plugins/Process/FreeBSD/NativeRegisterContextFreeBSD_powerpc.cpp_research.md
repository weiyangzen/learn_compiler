# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_powerpc.cpp

## Purpose
Implements the native FreeBSD PowerPC register context for GPR and FPR register sets.

## Important APIs/data structures
`CreateHostNativeRegisterContextFreeBSD`, `NativeRegisterContextFreeBSD_powerpc`, `GetRegisterInfoInterface`, register-set arrays, `GetSetForNativeRegNum`, `ReadRegisterSet`, `WriteRegisterSet`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, and `CopyHardwareWatchpointsFrom`.

## Control flow
The factory creates a PowerPC context. Register-set metadata separates GPR and FPR. Reads and writes identify the containing set from the native register number, transfer the FreeBSD register set through ptrace, and copy bytes to or from cached combined storage. All-register operations serialize the combined `reg` and `fpreg` data.

## Dependencies
Depends on FreeBSD PowerPC `<machine/reg.h>`, `RegisterContextFreeBSD_powerpc`, LLDB data buffers, register enums, and `NativeProcessFreeBSD::PtraceWrapper`.

## Integration points
Provides native PowerPC register access for FreeBSD lldb-server.

## Risks
PowerPC 32/64 layout selection must match `ArchSpec`. Hardware watchpoint copying is not a rich implementation. Register-set classification must stay synchronized with LLDB native register numbers.

## Test/build signals
PowerPC FreeBSD builds and GPR/FPR register read-write tests are the main signals.
