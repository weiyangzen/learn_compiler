# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/eh-frame-dwarf-unwind-val-offset.s

## Purpose
Assembly fixture for DWARF unwind rules using `DW_CFA_val_offset` semantics.

## Important APIs/Data Structures
Defines `bar`, `foo`, and `asm_main`. `foo` uses nonstandard return-address handling and records `%r12` reconstruction with `.cfi_val_offset`.

## Control Flow
`asm_main` sets up a frame and a nonstandard call into `foo`; `foo` calls `bar`, adjusts the synthetic return address, restores state through CFI-described rules, and jumps back.

## Dependencies
Depends on x86_64 assembler CFI directives and LLDB support for value-offset unwind rules.

## Integration Points
Tests LLDB DWARF unwind-plan interpretation for saved register values described relative to CFA rather than simple memory locations.

## Risks
Incorrect `DW_CFA_val_offset` handling can produce wrong preserved register values or fail to unwind through the nonstandard call.

## Test/Build Signals
No local RUN lines; parent tests check register/frame reconstruction.
