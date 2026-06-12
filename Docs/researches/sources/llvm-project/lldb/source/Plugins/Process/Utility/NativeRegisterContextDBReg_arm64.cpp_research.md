# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_arm64.cpp

## Purpose
`NativeRegisterContextDBReg_arm64.cpp` provides AArch64-specific debug-register control encoding and watchpoint range adjustment.

## Important APIs/data structures
It implements `GetWatchpointSize`, `AdjustWatchpoint`, `MakeBreakControlValue`, and `MakeWatchControlValue` for `NativeRegisterContextDBReg_arm64`.

## Control flow
Watchpoint size is decoded from byte-address-select bits. Adjustment aligns an address down to an 8-byte boundary and expands size when the requested range is unaligned, rejecting ranges that cannot fit. Breakpoint and watchpoint control values encode user-mode access and enable bits.

## Dependencies
It depends on `NativeRegisterContextDBReg_arm64.h`, LLDB logging, and inherited debug-register arrays.

## Integration points
AArch64 native register contexts use this specialization with the common base for ptrace-backed hardware breakpoints and watchpoints.

## Risks
AArch64 watchpoint alignment and byte-mask semantics are easy to misencode, especially for ranges crossing aligned boundaries. Read/write watch flags must match base-class normalization.

## Test/build signals
AArch64 native watchpoint tests should cover 1, 2, 4, and 8 byte watchpoints, unaligned starts, boundary crossing, and hit-address matching.
