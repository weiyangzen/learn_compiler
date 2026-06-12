# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg.cpp

## Purpose
`NativeRegisterContextDBReg.cpp` implements common hardware breakpoint and watchpoint management for native register contexts that expose debug-register arrays.

## Important APIs/data structures
It implements breakpoint/watchpoint count, set, clear, clear-all, hit-index, address, and hit-address APIs from `NativeRegisterContextDBReg`. State is held in `m_hbp_regs`, `m_hwp_regs`, max counts, and architecture-specific control values.

## Control flow
Operations first refresh hardware debug info, validate or adjust requested details, find a free slot while rejecting duplicates, update the local cache, and write the relevant debug-register set. On write failure, changes are reverted.

## Dependencies
It depends on `NativeRegisterContextDBReg.h`, LLDB logging, `RegisterValue`, `Status`, and subclass hooks for hardware-specific register IO.

## Integration points
AArch64, ARM, and LoongArch native register contexts inherit this code and provide control-value encoding plus ptrace read/write behavior.

## Risks
Cache and kernel register state can diverge if a subclass read/write hook is wrong. Slot selection uses the last free slot encountered and duplicate checks compare adjusted addresses.

## Test/build signals
Hardware breakpoint/watchpoint tests should cover duplicate rejection, clear rollback on write failure, hit detection, unaligned watchpoint adjustment, and count reporting.
