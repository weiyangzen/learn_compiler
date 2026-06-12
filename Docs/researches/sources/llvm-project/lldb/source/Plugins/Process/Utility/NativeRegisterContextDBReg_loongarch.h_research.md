# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_loongarch.h

## Purpose
`NativeRegisterContextDBReg_loongarch.h` declares the LoongArch specialization of native debug-register management.

## Important APIs/data structures
`NativeRegisterContextDBReg_loongarch` derives from `NativeRegisterContextDBReg` with enable bit `0x10U`. It overrides watchpoint sizing, watchpoint adjustment, and breakpoint/watchpoint control encoding.

## Control flow
The class supplies LoongArch-specific policy to the inherited slot-management algorithm.

## Dependencies
It depends on `NativeRegisterContextDBReg.h`.

## Integration points
Concrete LoongArch native process register contexts use this class to implement LLDB hardware breakpoints and watchpoints.

## Risks
The class inherits base breakpoint validation requiring 4-byte aligned, 4-byte breakpoints, which must match LoongArch hardware expectations.

## Test/build signals
Compile coverage comes from LoongArch register-context builds. Runtime tests should cover watchpoint insertion, clearing, and hit detection.
