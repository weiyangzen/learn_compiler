# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_x86.cpp

## Purpose
`NativeRegisterContextDBReg_x86.cpp` implements x86/x86_64 hardware watchpoint support using debug registers DR0-DR7.

## Important APIs/data structures
It implements `GetDR`, `IsWatchpointHit`, `GetWatchpointHitIndex`, `IsWatchpointVacant`, `SetHardwareWatchpointWithIndex`, `ClearHardwareWatchpoint`, `ClearWatchpointHit`, `ClearAllHardwareWatchpoints`, `SetHardwareWatchpoint`, `GetWatchpointAddress`, and `NumSupportedHardwareWatchpoints`. Helper functions compute DR6/DR7 masks.

## Control flow
The code maps LLDB watchpoint indices to DR registers based on architecture, checks DR6 status bits for hits, checks DR7 enable bits for vacancy, validates size and access mode, updates DRn and DR7, and clears DR6 when replacing a watchpoint.

## Dependencies
It depends on `NativeRegisterContextDBReg_x86.h`, LLDB logging/register values, and `lldb-x86-register-enums.h`.

## Integration points
x86 native register contexts use this helper to implement watchpoints through their `ReadRegister` and `WriteRegister` methods.

## Risks
Read-only watchpoints are promoted to read/write because x86 does not support read-only. NetBSD local enable-bit behavior drives use of global enable bits, so changing masks can regress NetBSD.

## Test/build signals
x86 watchpoint tests should cover all four slots, sizes 1/2/4/8, DR6 clearing, invalid flags, NetBSD-style readd behavior, and i386/x86_64 register-number mapping.
