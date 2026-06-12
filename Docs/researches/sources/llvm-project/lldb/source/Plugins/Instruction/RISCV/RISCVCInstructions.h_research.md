# Research: sources/llvm-project/lldb/source/Plugins/Instruction/RISCV/RISCVCInstructions.h

## Purpose
This header defines decoder helpers for RISC-V compressed (RVC) instructions. It translates 16-bit compressed encodings into the same `RISCVInst` variant types used for normal 32-bit instructions.

## Important APIs/data structures
`RxC` represents compressed register encodings and converts to `Rd` or `Rs`, applying the compact-register +8 convention unless disabled. Decoder functions include stack-pointer loads/stores (`DecodeC_LWSP`, `DecodeC_LDSP`, `DecodeC_SWSP`, `DecodeC_SDSP`), compact loads/stores, jumps, branches, immediates, shifts, arithmetic, and compressed floating-point load/store forms.

## Control flow
`EmulateInstructionRISCV.cpp` selects these functions from the `PATTERNS` table when a compressed opcode matches. Each function extracts scattered immediate/register fields, performs reserved/hint/invalid checks where needed, sign-extends immediates, and returns an equivalent base instruction variant such as `ADDI`, `JALR`, `B`, `LW`, `LD`, `SW`, `SD`, `FLW`, or `FSD`.

## Dependencies
The header depends on RISC-V LLDB register enums and `RISCVInstructions.h` for shared instruction structs and decode primitives.

## Integration points
Compressed instructions integrate into the normal executor by lowering to existing `RISCVInst` alternatives. This means most RVC instructions require no separate executor logic and inherit PC sizing from `DecodeResult::is_rvc`.

## Risks
RVC immediates are manually reconstructed bit by bit, so off-by-one bit placement or sign-extension mistakes directly affect stepping and emulation. Some compressed forms become `HINT`, `RESERVED`, or `INVALID`, and executor behavior for those determines whether emulation silently succeeds or fails.

## Test/build signals
Build verifies the inline decoder functions compile with the shared variant types. Tests should decode representative compressed stack loads/stores, jumps, conditional branches, SP-relative immediates, arithmetic aliases, and RV32/RV64-only compressed forms.
