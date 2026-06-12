# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/ARMUtils.h

## Purpose
`ARMUtils.h` is a header-only collection of ARM/Thumb instruction helper routines used by LLDB process-utility code that decodes or emulates ARM instructions. It centralizes bitfield extraction, immediate expansion, carry-aware shifts, and ARM-specific validity checks.

## Important APIs/data structures
The important APIs are inline functions such as `DecodeImmShift*`, `DecodeRegShift`, `LSL_C`, `LSR_C`, `ASR_C`, `ROR_C`, `RRX_C`, `Shift_C`, `ARMExpandImm_C`, `ThumbExpandImm_C`, `ThumbImm12`, `ThumbImm7Scaled`, `ThumbImm8Scaled`, and `BadReg`. These operate on `uint32_t` instruction words and `ARM_ShifterType` values from `ARMDefines.h`.

## Control flow
Most functions are direct switch or bitfield transformations. Shift helpers return both the shifted value and carry through an out-parameter, and immediate expansion paths branch on opcode encoding classes before composing or rotating immediate values.

## Dependencies
The file depends on `ARMDefines.h`, `InstructionUtils.h`, `llvm/ADT/bit.h`, and `llvm/Support/MathExtras.h`. It lives in `lldb_private`.

## Integration points
Consumers use these helpers when LLDB needs architecture-accurate ARM instruction interpretation, especially for software stepping and register-context logic.

## Risks
Small bit-position mistakes can silently corrupt decoded branch targets, immediates, or carry flags. The inline/header-only style also spreads ABI and compile-time dependencies to every includer.

## Test/build signals
Build coverage comes through ProcessUtility and ARM-specific LLDB targets. Useful tests are instruction-emulation and software-single-step cases that validate edge shifts, rotates by zero, Thumb immediates, and bad-register checks.
