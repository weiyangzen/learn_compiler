# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_powerpc.h

## Purpose
Declares the native FreeBSD PowerPC register context.

## Important APIs/data structures
`NativeRegisterContextFreeBSD_powerpc`, `RegSetKind`, register-set methods, per-register read/write, all-register save/restore, `CopyHardwareWatchpointsFrom`, `m_reg_data`, `GetSetForNativeRegNum`, and register-set helpers.

## Control flow
The class stores combined FreeBSD `reg` and `fpreg` bytes and maps native register numbers to either the GP or FP ptrace register set.

## Dependencies
Only compiled under `__powerpc__`; depends on FreeBSD machine register headers and `RegisterContextFreeBSD_powerpc`.

## Integration points
Selected by the FreeBSD native register-context factory on PowerPC hosts.

## Risks
Architecture gating and register-layout assumptions are central risks. Any new register class requires extending `RegSetKind` and storage handling.

## Test/build signals
PowerPC FreeBSD compilation and factory construction validate the declared surface.
