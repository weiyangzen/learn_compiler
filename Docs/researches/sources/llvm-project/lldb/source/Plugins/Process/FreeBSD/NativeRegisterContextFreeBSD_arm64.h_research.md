# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_arm64.h

## Purpose
Declares the native FreeBSD AArch64 register context with hardware debug-register integration.

## Important APIs/data structures
`NativeRegisterContextFreeBSD_arm64`, `NativeRegisterContextDBReg_arm64`, register-set methods, all-register save/restore, `CopyHardwareWatchpointsFrom`, `m_reg_data`, `m_dbreg`, `m_read_dbreg`, `ReadHardwareDebugInfo`, and `WriteHardwareDebugRegs`.

## Control flow
The class combines FreeBSD `reg`/`fpreg` storage for normal registers with `dbreg` storage for hardware debug resources.

## Dependencies
Only compiled under `__aarch64__`; depends on FreeBSD machine register headers, `RegisterInfoPOSIX_arm64`, and LLDB's arm64 DBReg helper.

## Integration points
Selected by the FreeBSD native register-context factory on AArch64 hosts and used by watchpoint/breakpoint code.

## Risks
Struct padding/alignment assumptions are explicit and need unit coverage. Lazy debug-register reads require correct invalidation/copy behavior.

## Test/build signals
AArch64 FreeBSD builds plus register and hardware-watchpoint tests validate this header's contract.
