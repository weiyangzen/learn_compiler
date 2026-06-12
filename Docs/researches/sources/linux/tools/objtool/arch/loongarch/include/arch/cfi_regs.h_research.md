# Research: sources/linux/tools/objtool/arch/loongarch/include/arch/cfi_regs.h

## Purpose

`cfi_regs.h` defines the LoongArch register numbering used by objtool's call-frame-information model. It lets generic CFI code reason about LoongArch stack pointer, return address, frame pointer, argument, temporary, and saved registers using stable `CFI_*` indexes.

## Important APIs and Data Structures

- `CFI_RA`, `CFI_TP`, `CFI_SP`, `CFI_A0` through `CFI_A7`, `CFI_T0` through `CFI_T8`, `CFI_FP`, and `CFI_S0` through `CFI_S8` map LoongArch GPRs into CFI indexes.
- `CFI_NUM_REGS` sets the size of `struct cfi_state::regs` and related arrays for LoongArch.
- The constants are consumed by `arch_reg_name[]`, the LoongArch decoder, ORC conversion, and shared CFI validation.

## Control Flow

This header has no runtime control flow. Its definitions are compiled into CFI-state initialization, stack-operation decoding, callee-saved register checks, and ORC record generation.

## Dependencies

It is included by generic `objtool/cfi.h` through the architecture include path. Consumers assume the register numbers match LoongArch instruction encodings and `asm/orc_types.h` mappings.

## Integration Points

`arch/loongarch/decode.c` compares decoded register fields against these constants when recognizing stack pointer and frame pointer operations. `arch/loongarch/orc.c` maps `CFI_SP`, `CFI_FP`, and `CFI_RA` into ORC fields. Generic `check.c` indexes `struct cfi_state` arrays using `CFI_NUM_REGS`.

## Risks

Changing any numeric value would reinterpret existing stack operations and ORC entries. `CFI_FP` and `CFI_S0` share the same register number by ABI convention; treating them as distinct would break frame-pointer tracking. The array size must cover the largest valid index.

## Test and Build Signals

Build failures in CFI arrays or `arch_reg_name[]` indicate inconsistent register counts. Runtime signals include correct unwind validation for functions saving RA/FP/S registers and no out-of-bounds CFI indexing during LoongArch objtool runs.
