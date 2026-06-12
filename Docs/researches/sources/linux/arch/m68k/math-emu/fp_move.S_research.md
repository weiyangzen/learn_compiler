# Research: sources/linux/arch/m68k/math-emu/fp_move.S

## Purpose
This assembly file emulates `fmove` transfers between emulated FP registers and integer registers or memory, including format conversion between internal extended precision and external operand formats.

## Important APIs/Data Structures
The exported entry point is `fp_fmove_fp2mem`. The file depends on decode macros from `fp_decode.h`, FPU state layout from `fp_emu.h`, and conversion helpers such as `fp_conv_ext2long`, `fp_conv_ext2single`, `fp_conv_ext2double`, `fp_conv_ext2byte`, and `fp_normalize_ext`.

## Control Flow
The routine first decodes the destination format and addressing mode. Data-register destinations take a dedicated path that normalizes the source FP register, converts it to the requested integer or single format, merges the result into the selected general register, and finishes through `fp_final`. Memory destinations decode effective addresses, copy the source FP register to a temporary stack image, normalize it, and then branch by format to store long, single, extended, word, double, or byte results. Packed format is explicitly unsupported and falls through to `fp_ill`.

## Dependencies
Dependencies are `fp_scan.S` for dispatch, `fp_util.S` for all normalization/conversion helpers and common finalization labels, `fp_entry.S` for general register access, and the user-memory access macros for faultable stores.

## Integration Points
`fp_scan.S` enters this file when the opcode is a register-to-`<ea>` move. Final exception/status synthesis still happens through `fp_final` and related labels in `fp_util.S`.

## Risks
This path mixes opcode decode, general-register merging, and user-memory writes, so it is sensitive to both addressing-mode correctness and exact format conversion behavior. Packed-decimal moves are not implemented. The code uses stack temporaries and assumes specific register liveness conventions from the decode front-end, which makes maintenance brittle.

## Test/Build Signals
Build signal: successful assembly with conversion/helper symbols resolved. Runtime signals are correct `fmove` behavior across data-register, memory, and format combinations, plus clean SIGSEGV generation on faulting user addresses.
