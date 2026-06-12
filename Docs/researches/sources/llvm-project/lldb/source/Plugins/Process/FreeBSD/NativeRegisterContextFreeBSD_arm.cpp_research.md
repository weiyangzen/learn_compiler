# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_arm.cpp

## Purpose
Implements the native FreeBSD ARM register context for general-purpose and VFP register access.

## Important APIs/data structures
`CreateHostNativeRegisterContextFreeBSD`, `NativeRegisterContextFreeBSD_arm`, `GetRegisterInfo`, register-set enumeration, `ReadRegisterSet`, `WriteRegisterSet`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, and `CopyHardwareWatchpointsFrom`.

## Control flow
The factory creates the context on ARM hosts. Register-set reads and writes use ptrace with FreeBSD `reg` and `vfp_state` storage. Per-register reads refresh the containing set, copy bytes into `RegisterValue`, and writes update bytes then write the whole set back. All-register save/restore serializes the combined storage.

## Dependencies
Depends on FreeBSD `<machine/reg.h>` and `<machine/vfp.h>`, ARM POSIX register info, LLDB data buffers, and `NativeProcessFreeBSD::PtraceWrapper`.

## Integration points
Used by FreeBSD native threads to expose ARM registers to lldb-server and LLDB clients.

## Risks
Register offsets must match FreeBSD kernel structs and LLDB register-info offsets. Hardware watchpoint copy is effectively unsupported, so callers must tolerate an error or no-op behavior.

## Test/build signals
FreeBSD ARM register tests should cover GPR/FPR read-write and all-register save/restore.
