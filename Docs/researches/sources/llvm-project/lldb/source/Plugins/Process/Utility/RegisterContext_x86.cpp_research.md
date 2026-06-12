# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContext_x86.cpp

## Purpose
This implementation provides conversion helpers between x87 full 16-bit tag words and FXSAVE abridged 8-bit tag words. LLDB needs this because some protocols and save areas represent x87 stack register emptiness/classification differently.

## Important APIs/data structures
`AbridgedToFullTagWord(uint8_t, uint16_t, ArrayRef<MMSReg>)` converts FXSAVE tag data into FSAVE/GDB-style two-bit tags. It uses the x87 status word TOP bits and `MMSReg` mantissa/exponent fields to classify non-empty registers as normal, zero, denormal, infinity, or NaN. `FullToAbridgedTagWord(uint16_t)` converts full tags back to one-bit non-empty flags.

## Control flow
`AbridgedToFullTagWord()` starts from physical FPU register 7 adjusted by TOP, scans the abridged bits from high to low, appends two-bit tag entries, and rotates the ST index. `FullToAbridgedTagWord()` scans two-bit fields from high to low and emits one bit per register where any tag other than `11` means non-empty.

## Dependencies
The file depends on `RegisterContext_x86.h` for `MMSReg` and function declarations, and LLVM `ArrayRef` through the header.

## Integration points
Platform x86 register contexts use these helpers when translating between native FXSAVE buffers and LLDB/GDB remote protocol register representations.

## Risks
The TOP-based rotation and high-to-low bit order are easy to break. Misclassification affects floating-point register display and remote protocol compatibility. The function assumes `st_regs` has all eight x87 registers.

## Test/build signals
Useful tests include all-empty, all-normal, zero, denormal, infinity/NaN, and nonzero TOP cases. A round-trip full-to-abridged-to-full test should allow expected information loss from abridging but verify empty/non-empty consistency.
