# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_arm.h

## Purpose
Declares the native FreeBSD ARM register context.

## Important APIs/data structures
`NativeRegisterContextFreeBSD_arm`, register-set methods, per-register read/write, all-register save/restore, `CopyHardwareWatchpointsFrom`, `m_reg_data`, and private register-set helpers.

## Control flow
The class stores enough bytes for FreeBSD `reg` plus `vfp_state` and uses private helpers to transfer register sets through ptrace.

## Dependencies
Only compiled under `__arm__`; depends on FreeBSD machine register headers and `RegisterInfoPOSIX_arm`.

## Integration points
Selected by the FreeBSD native register-context factory on ARM hosts.

## Risks
Host preprocessor gating means cross-architecture builds will not include this class. The storage layout must remain synchronized with FreeBSD headers.

## Test/build signals
Compilation on ARM FreeBSD and factory creation are the key signals.
