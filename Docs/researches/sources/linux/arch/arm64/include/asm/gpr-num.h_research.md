# Research: sources/linux/arch/arm64/include/asm/gpr-num.h

## Purpose
Defines a stable mapping from textual general-purpose register names to register numbers for both assembler and inline-assembly string generation.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_GPR_NUM_H`, `__DEFINE_ASM_GPR_NUMS`.

## Control Flow
No runtime flow exists. The file emits `.equ` directives directly in assembly mode and a stringified equivalent macro for C-side inline assembly.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Useful to assembly helpers or generated assembly that want machine-readable register numbers without duplicating tables.

## Risks
Small numbering tables are easy to overlook, but any mismatch would poison every generated instruction that relies on them.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
