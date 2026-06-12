# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_arm.h

## Purpose
`NativeRegisterContextDBReg_arm.h` declares the ARM specialization of native debug-register management.

## Important APIs/data structures
`NativeRegisterContextDBReg_arm` derives from `NativeRegisterContextDBReg` with enable bit `0x1U`. It overrides watchpoint sizing/adjustment, breakpoint adjustment, control-value creation, and breakpoint validation.

## Control flow
The class delegates slot lifecycle to the base while supplying ARM encoding rules. It allows breakpoints of size 2 or 4 to support Thumb and ARM instructions.

## Dependencies
It depends on `NativeRegisterContextDBReg.h`.

## Integration points
Concrete ARM native register contexts inherit or compose this specialization to expose LLDB's hardware breakpoint/watchpoint API.

## Risks
The validation override ignores address alignment, so implementation-side adjustment must remain correct.

## Test/build signals
Build coverage comes from ARM native process support. Tests should validate breakpoint sizes and watchpoint range encoding.
