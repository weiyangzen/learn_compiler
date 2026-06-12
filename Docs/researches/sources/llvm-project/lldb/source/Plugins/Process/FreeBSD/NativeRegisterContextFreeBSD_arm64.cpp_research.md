# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_arm64.cpp

## Purpose
Implements the native FreeBSD AArch64 register context, including GPR/FPR access and hardware debug register support.

## Important APIs/data structures
`CreateHostNativeRegisterContextFreeBSD`, `NativeRegisterContextFreeBSD_arm64`, `GetRegisterInfo`, `ReadRegisterSet`, `WriteRegisterSet`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `CopyHardwareWatchpointsFrom`, `ReadHardwareDebugInfo`, and `WriteHardwareDebugRegs`.

## Control flow
The factory creates the context and configures arm64 register flags under a mutex. Register reads/writes choose the containing FreeBSD `reg` or `fpreg` set, transfer it via ptrace, and copy bytes between cached storage and `RegisterValue`. Hardware debug info is lazily read into `dbreg` and writeback updates hardware breakpoint/watchpoint registers.

## Dependencies
Depends on FreeBSD `reg`, `fpreg`, and `dbreg` structures, `NativeRegisterContextDBReg_arm64`, `Arm64RegisterFlagsDetector`, LLDB data buffers, and `NativeProcessFreeBSD::PtraceWrapper`.

## Integration points
Feeds arm64 native register, breakpoint, and watchpoint support for FreeBSD lldb-server.

## Risks
Alignment differences between FreeBSD structs and LLDB register layouts are called out in the header and must remain tested. Hardware debug register availability depends on kernel support.

## Test/build signals
Tests should cover arm64 GPR/FPR read-write, hardware watchpoint transfer, and register flags detection.
