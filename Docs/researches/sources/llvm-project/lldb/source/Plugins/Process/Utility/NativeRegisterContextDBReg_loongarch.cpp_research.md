# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg_loongarch.cpp

## Purpose
`NativeRegisterContextDBReg_loongarch.cpp` implements LoongArch-specific debug-register encoding for the common native breakpoint/watchpoint base.

## Important APIs/data structures
It implements `GetWatchpointSize`, `AdjustWatchpoint`, `MakeBreakControlValue`, and `MakeWatchControlValue`.

## Control flow
Watchpoint sizing is decoded from control bits. Adjustment validates supported sizes and address alignment/range constraints. Control-value creation uses the LoongArch enable-bit convention supplied by the subclass constructor.

## Dependencies
It depends on `NativeRegisterContextDBReg_loongarch.h`, logging utilities, `RegisterValue`, and inherited `DREG` storage.

## Integration points
LoongArch native register contexts combine this file's encodings with the base debug-register slot manager and platform-specific ptrace operations.

## Risks
LoongArch uses a different enable bit from ARM/AArch64 (`0x10U` in the header). Mixing encodings would make LLDB think disabled slots are active or active slots are free.

## Test/build signals
LoongArch hardware watchpoint tests should verify supported sizes, control encodings, and hit-address reporting.
