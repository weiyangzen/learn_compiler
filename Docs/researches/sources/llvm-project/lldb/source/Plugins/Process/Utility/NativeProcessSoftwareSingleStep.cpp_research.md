# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeProcessSoftwareSingleStep.cpp

## Purpose
`NativeProcessSoftwareSingleStep.cpp` implements architecture-assisted software single stepping for native processes by emulating one instruction to predict the next program counters and planting temporary breakpoints.

## Important APIs/data structures
It implements `NativeProcessSoftwareSingleStep::SetupSoftwareSingleStepping`. Internal `EmulatorBaton` carries a `NativeProcessProtocol` and `NativeRegisterContext`; callbacks provide memory/register reads and reject writes.

## Control flow
The function creates an `EmulateInstruction`, wires read/write callbacks, reads the current PC, evaluates the instruction, collects next-PC candidates, and sets software breakpoints at those addresses through the native process.

## Dependencies
It depends on `NativeProcessSoftwareSingleStep.h`, `EmulateInstruction`, `NativeRegisterContext`, `RegisterValue`, `Status`, and `std::unordered_map`.

## Integration points
Native process plugins use this helper when hardware single stepping is unavailable or inappropriate for the target architecture.

## Risks
Emulation accuracy is critical. If the emulator cannot read memory/registers or misses a branch target, stepping can run past the intended instruction. Write callbacks intentionally fail, so instructions requiring side-effect emulation may not be supported.

## Test/build signals
Native stepping tests should cover conditional branches, multiple next PCs, memory-read failures, register-read failures, and temporary breakpoint insertion failure.
