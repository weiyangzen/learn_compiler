# Research: sources/linux/arch/x86/math-emu/fpu_tags.c

## Purpose
Implements x87 tag-word manipulation and basic classification helpers for the emulator's register stack.

## Important APIs/Data Structures
Key functions are `FPU_pop()`, `FPU_gettag0()`, `FPU_gettagi()`, `FPU_gettag()`, `FPU_settag0()`, `FPU_settagi()`, `FPU_settag()`, `FPU_Special()`, `isNaN()`, `FPU_empty_i()`, `FPU_stackoverflow()`, and the copy helpers `FPU_copy_to_regi/1/0()`.

## Control Flow
Most functions are direct tag-word bitfield reads or writes keyed by `top`. Classification helpers inspect exponent/significand patterns to distinguish denormals, infinities, and NaNs. The copy helpers duplicate a register payload and update the destination tag in one step.

## Dependencies
Depends on the tag encodings and register-copy helpers from `fpu_emu.h`, plus global state aliases from `fpu_system.h`.

## Integration Points
This file underpins almost every opcode handler because the emulator is stack/tag driven. Stack overflow/empty checks, masked exception responses, and register duplication all route through these helpers.

## Risks
The tag word is the emulator's truth source for stack occupancy and operand class. Any bug here turns valid data into empty slots, loses NaN/infinity classification, or corrupts push/pop behavior globally.

## Test/Build Signals
No standalone tests are present. Integration signals are pervasive call sites and the internal error numbering referenced from `errors.c` comments, even though this specific file does not emit those codes directly in the shown subset.
