# Research: sources/linux/tools/objtool/arch/x86/include/arch/cfi_regs.h

## Purpose

`cfi_regs.h` defines the x86 register indexes used by objtool's generic CFI engine. It gives stack validation, ORC conversion, and instruction decoding a shared numbering for general-purpose registers and the synthetic return-address slot.

## Important APIs and Data Structures

- `CFI_AX` through `CFI_R15` map x86 GPRs into indexes 0 through 15.
- `CFI_RA` is index 16 for the return address.
- `CFI_NUM_REGS` is 17.
- `CFI_BP`, `CFI_SP`, and other callee-saved/caller-saved constants are used extensively in stack-operation decoding.

## Control Flow

The header has no runtime control flow. Its constants are compiled into x86 decoding, CFI-state arrays, ORC translation, and validation checks.

## Dependencies

It is included by `objtool/cfi.h` and must stay synchronized with x86 ORC register mappings and `arch_reg_name[]` in `arch/x86/decode.c`.

## Integration Points

The x86 decoder emits stack operations against these register indexes. `check.c` updates CFI state for SP/BP/DRAP and saved registers using them. `arch/x86/orc.c` maps selected bases such as AX, DX, SP, BP, DI, R10, and R13 into ORC encodings.

## Risks

Renumbering any constant changes the meaning of stored CFI state and ORC entries. `CFI_RA` must remain outside the hardware GPR range. Any new ORC hint register support must be reflected both here and in x86 ORC/decode mapping.

## Test and Build Signals

Build signals include matching `arch_reg_name[]` length and successful CFI array indexing. Behavioral signals include correct frame-pointer validation, DRAP handling, ORC dump output, and no mismatched register names in stack-state warnings.
