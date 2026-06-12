# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_arm64.cpp

## Purpose
Reads saved AArch64 register state from FreeBSD kernel PCB data, accounting for different FreeBSD 13 and 14 PCB layouts.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_arm64`, `ReadRegister`, `GetOsreldate`, POSIX arm64 register info, and LLDB symbol/memory APIs.

## Control flow
`ReadRegister` finds the kernel `osreldate` symbol when possible, chooses the FreeBSD 14-or-newer or FreeBSD 13 PCB mirror, reads it from process memory, and maps saved x registers, fp, sp, and pc-from-lr. Write paths are disabled.

## Dependencies
Depends on FreeBSD arm64 PCB layout, `osreldate` kernel symbol availability, little-endian data helpers, LLDB target image lookup, and process memory reads.

## Integration points
Used by `ThreadFreeBSDKernelCore` for AArch64 kernel dumps and feeds register display and unwinding from saved PCB state.

## Risks
Defaulting to the FreeBSD 14 layout when `osreldate` is missing can misread older dumps. PC is synthesized from LR, so it may represent a resume/return point rather than a precise trapping PC.

## Test/build signals
AArch64 kernel-core register tests should cover both FreeBSD 13 and 14 layouts and missing `osreldate` fallback logging.
