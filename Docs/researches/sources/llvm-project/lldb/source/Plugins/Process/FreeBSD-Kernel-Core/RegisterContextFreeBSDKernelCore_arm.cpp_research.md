# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_arm.cpp

## Purpose
Reads saved ARM register state for FreeBSD kernel-core threads from the thread's PCB switchframe.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_arm`, `ReadGPR`, `ReadFPR`, `ReadRegister`, `WriteRegister`, `RegisterContextPOSIX_arm`, and ARM LLDB register enums.

## Control flow
`ReadRegister` rejects invalid PCB addresses, reads a local struct mirroring the FreeBSD ARM switchframe from process memory, and maps saved r4-r12, sp, lr, and pc to LLDB registers. Write paths are disabled.

## Dependencies
Depends on FreeBSD ARM `struct switchframe` layout, endian helpers, LLDB process memory reads, and POSIX ARM register info.

## Integration points
Created by `ThreadFreeBSDKernelCore` for ARM kernel-core threads and used by unwinding/register display.

## Risks
Only callee-saved/switchframe registers are available. Layout drift in FreeBSD headers or a bad PCB address yields missing registers.

## Test/build signals
Register-display tests on ARM kernel dumps should show saved switchframe registers; write attempts should fail.
