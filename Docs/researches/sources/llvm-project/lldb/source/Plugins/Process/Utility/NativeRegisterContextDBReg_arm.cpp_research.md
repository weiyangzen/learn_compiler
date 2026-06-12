# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_arm.cpp

## Purpose
`NativeRegisterContextDBReg_arm.cpp` provides ARM-specific debug-register encodings and address adjustments for the common native debug-register base.

## Important APIs/data structures
It implements `GetWatchpointSize`, `AdjustWatchpoint`, `AdjustBreakpoint`, `MakeBreakControlValue`, and `MakeWatchControlValue` for ARM.

## Control flow
Watchpoint adjustment rejects zero or over-4-byte ranges, aligns unaligned addresses down to a 4-byte word, and expands size to an encodable byte mask. Breakpoint adjustment aligns Thumb/ARM addresses appropriately. Control value creation encodes byte-address-select, access type, user-mode selection, and enable bits.

## Dependencies
It depends on `NativeRegisterContextDBReg_arm.h`, LLDB logging, and inherited register arrays/control conventions.

## Integration points
ARM native register contexts use this subclass for ARM hardware breakpoint/watchpoint setup while the base class handles slot management and writes.

## Risks
ARM watchpoints can cover only bytes within one 4-byte aligned word. Incorrect expansion can watch more bytes than requested or reject valid cases.

## Test/build signals
ARM watchpoint tests should cover unaligned 1-4 byte ranges, ranges crossing a word boundary, Thumb 2-byte breakpoints, and control-value size encodings.
