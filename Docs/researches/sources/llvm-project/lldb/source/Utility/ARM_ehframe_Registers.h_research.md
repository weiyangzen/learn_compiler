# Research: sources/llvm-project/lldb/source/Utility/ARM_ehframe_Registers.h

## Purpose
`ARM_ehframe_Registers.h` defines the ARM register numbers used in `.eh_frame` unwind information for the core ARM register set.

## Important APIs and data structures
- The enum uses `ehframe_`-prefixed constants in the global namespace.
- It defines `ehframe_r0` through `ehframe_r12`, followed by `ehframe_sp`, `ehframe_lr`, `ehframe_pc`, and `ehframe_cpsr`.
- The file comments state that EH-frame numbering should match DWARF register numbers.

## Control flow
This header contains no executable code. It only provides guarded enum constants.

## Dependencies
The file has include guards and no explicit includes. It relies on consumers to include it where global enum constants are acceptable.

## Integration points
ARM EH-frame parsers and unwind-plan builders use these constants to translate unwind rules for stack pointer, link register, PC, CPSR, and general-purpose registers.

## Risks
Only the core register set is represented here; consumers needing VFP/Neon or other ARM DWARF registers must use the broader DWARF header or another mapping. Global names can collide in broad include contexts. Divergence from DWARF numbering would break EH-frame unwinding.

## Test/build signals
Tests should verify EH-frame mappings for R0-R12, SP, LR, PC, and CPSR and compare them with the corresponding ARM DWARF constants. Build coverage should include ARM EH-frame unwind code.
