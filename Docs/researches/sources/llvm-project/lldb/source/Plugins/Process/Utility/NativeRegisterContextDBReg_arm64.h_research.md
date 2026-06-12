# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_arm64.h

## Purpose
`NativeRegisterContextDBReg_arm64.h` declares the AArch64 specialization of the native debug-register base.

## Important APIs/data structures
`NativeRegisterContextDBReg_arm64` derives from `NativeRegisterContextDBReg` using enable bit `0x1U` and overrides watchpoint sizing, watchpoint adjustment, and breakpoint/watchpoint control encoding.

## Control flow
The subclass provides architecture policy while inherited code handles hardware slot selection, duplicate rejection, cache updates, and register writes.

## Dependencies
It depends on `NativeRegisterContextDBReg.h`.

## Integration points
Concrete Linux/FreeBSD AArch64 native register contexts can use this class for LLDB hardware breakpoint/watchpoint operations.

## Risks
The header does not expose breakpoint validation, so it inherits the base rule requiring 4-byte aligned, 4-byte breakpoints.

## Test/build signals
Architecture register-context tests validate the override behavior through public LLDB watchpoint and breakpoint APIs.
